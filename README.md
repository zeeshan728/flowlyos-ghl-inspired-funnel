# FlowlyOS Done-For-You funnel, modeled on the GoHighLevel trial page

Built Dec 20, 2026. One funnel, no A/B split. The existing A/B folder (/workspace/flowly-ab-funnels) was not changed.

## Files
- index.html : lander. Split hero (headline, 3 bullets, CTA, VSL), Marisa Peer proof tiles plus two doubt-breaker cards, "Sound familiar?" question band, old way vs new way, 3 step journey, DIY vs FlowlyOS table, 3-pillar "What we do" system, pricing card with a 3-practice monthly capacity note, team, who it is for, 4 step qualification quiz, guarantee, FAQ, dark closing CTA.
- confirmation.html : the v2 boy confirmation page, unchanged except VARIANT and "strategy call" changed to "call" in the email fallback.
- assets/ : logo, posters, OG image, photo.
- videos/boy-lander-vsl.mp4 (1:31) and videos/boy-confirm-vsl.mp4 (1:20). The boy VSLs were used because the lander video is shorter (girl lander is 2:01).
- preview/ : screenshots at 1440x900, 1024x640 and 390x844.
- _build/ : build pieces and the Playwright test (test.py, test-result.json).

## What came from the competitor study
Structure and tone only: hero with bullets and one repeated CTA, proof tiles under the hero, a question band, alternating step blocks, a comparison table, a clear cost block, a dark closing band, and easy questions before contact details. No GoHighLevel copy, logos, colors or testimonials were used. Study notes: /workspace/ghl-funnel-study/notes.md

## Flow
CTA "See If You Qualify" scrolls to the quiz. The quiz asks practice and offer, then revenue. "Just starting out" or under $15k/mo is stopped before any personal info. Qualified leads give contact details, tick the $5,000-$8,000/mo budget box, and go to confirmation.html with only ?lead=<id> plus UTMs in the URL.

## CONFIG (in the script block of both pages)
FORM_ENDPOINT, BOOKING_URL, META_PIXEL_ID, POSTHOG_KEY, GA4_ID, PRIVACY_POLICY_URL, LANDER_VSL_URL / CONFIRM_VSL_URL, SHOW_PLACEHOLDERS. Same as v2. Set the same values on both pages.

## Before launch
1. Fill FORM_ENDPOINT, BOOKING_URL and analytics IDs.
2. Confirm FAQ terms (month to month, cancel any time, nothing owed until scope is agreed).
3. Add real founder headshots and an approved Marisa Peer quote, or set SHOW_PLACEHOLDERS=false.
4. The lander VSL says "20,000 new leads last month"; the page uses the verified 19,422 leads in 90 days.
5. The confirmation VSL says "Your strategy call ... is officially booked" and shows a mock calendar, but the visitor has not booked yet. Consider a re-cut or a new poster.
6. Set an absolute og:image URL after deploy.
