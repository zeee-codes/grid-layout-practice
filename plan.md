# Build Log and Layout Approach

## What I did (start to end)
1. Reviewed the reference layout and listed each visible card, its copy, and its position.
2. Rebuilt the HTML into a single grid-based layout with named areas for each card.
3. Matched typography (DM Sans), card radius, shadows, and base colors to the screenshot.
4. Added the hero panel layers (pink orb, main image, floating mini-cards) using absolute positioning.
5. Matched the copy exactly to the reference.
6. Added responsive breakpoints so the layout stacks on smaller screens.
7. Updated the layout to fit inside the viewport without scrolling on desktop.
8. Replaced placeholders with the local images that exist in the repo:
	 - progress ring: cahrt.png
	 - views trend pill: c21.png
	 - views heart badge: heart.png
	 - users badge: c3.png
	 - users trend pill: c3_2.png
	 - hero image: girl.png
	 - mini growth card: growth.png
	 - future object: black.png
9. Left the remaining image tags as placeholders for you to swap in later.

## Division approach (grid + areas)
- I split the page into 4 columns and 3 rows using CSS Grid.
- The layout is defined with grid-template-areas so each card has a named slot:
	- Row 1: progress | views | users | team
	- Row 2: progress | hero (spans 2 columns) | team
	- Row 3: agency | font | future | cubo
- The progress card spans two rows (left column), which matches the tall card in the reference.
- The hero card spans two columns (middle) to match the large center panel.
- Each card is a section with its own class so spacing and internal layout can be tuned independently.

## Why this structure works
- The screenshot is a modular dashboard with consistent gutters and rounded cards.
- Named grid areas make it easy to keep the structure stable while adjusting sizes.
- The hero panel needs layered elements, so absolute positioning inside that card is the cleanest fit.