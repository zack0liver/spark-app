# Spark — Bugs

Only things that are **broken or not working as intended**. Ideas, new features, polish and design changes go in `ENHANCEMENTS.md`.

## How to log a bug

Add it under **Open** with the next number:

```
### BUG-00N: Short description
- **Found:** YYYY-MM-DD
- **What happens:** what goes wrong
- **Expected:** what should happen instead
- **Steps:** how to make it happen (skip if obvious)
- **Where:** browser and device, only if known or it matters (e.g. Safari on iPhone, Chrome on desktop)
- **Notes:** suspected cause, what's been tried (optional)
```

When it's fixed, move it to **Fixed** and add a `**Fixed:**` line with the date and what changed.

## Open

### BUG-002: Save success animation not triggering
- **What happens:** After tapping "Save Spark", the idea saves to Firestore and appears in browse view, but the success overlay animation (checkmark pop-in + "Spark saved!" text + workspace clear/reset) does not display.
- **Expected:** Full-screen overlay with animated checkmark, then fade out and cleared textarea.
- **Notes:** Animations are scoped to the `.save-success.show` class. The class is being added in the save handler but the overlay isn't appearing visually. May need to debug with browser DevTools to check whether the overlay element is rendering and the animation keyframes are firing.

## Fixed

### BUG-001: Browse view blank on swipe left
- **What happens:** Swiping left from the capture view to the browse view results in a completely blank page. The "No ideas yet" empty state and any saved idea cards are not rendering.
- **Expected:** Should show idea cards (or the empty state if no ideas are saved).
- **Notes:** Likely a CSS/layout issue with the views-slider or browse-view sizing after the layout refactor.
- **Fixed:** Ideas now appear when swiping left.
