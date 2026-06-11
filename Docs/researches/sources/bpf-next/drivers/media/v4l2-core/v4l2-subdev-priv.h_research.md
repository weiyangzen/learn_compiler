# Research: sources/bpf-next/drivers/media/v4l2-core/v4l2-subdev-priv.h

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/media/v4l2-core/v4l2-subdev-priv.h`
Purpose: private header exposing privacy-LED helpers for internal subdev code.

Important symbols/configuration:
- Declares `v4l2_subdev_get_privacy_led()` and `v4l2_subdev_put_privacy_led()`.

Dependencies/integration:
- Included by `v4l2-subdev.c`; not a public UAPI or general external header in this subset.

Risks:
- Comment typo (`pivate`) only; otherwise minimal surface.

Study notes:
- Signals that privacy LED management is intentionally internalized behind narrow helpers.
