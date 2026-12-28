# Target board

A live wall of goals for events. Guests add a target through a Google Form; this page reads the linked Google Sheet every 8 seconds and shows each target as a tag, with a count and a tally by area.

Open it with your own sheet and form:

```
https://yonghwa11701-hash.github.io/target-board/?sheet=SHEET_ID&form=FORM_LINK
```

Add `&host=1` on the projector screen to get a "Hide on this screen" button on each tag.

The sheet must be shared as "Anyone with the link: Viewer", so do not collect email addresses or other personal data in the form. Expected question titles: First name, Your target, Area, By when, and optionally Group. Add `&group=NAME` to show only that group's targets (a filter, not privacy: anyone with the sheet link can read every row).

## Licence

[MIT](LICENSE)
