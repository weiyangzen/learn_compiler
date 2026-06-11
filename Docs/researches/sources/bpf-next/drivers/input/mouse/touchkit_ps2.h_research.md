# Research: sources/bpf-next/drivers/input/mouse/touchkit_ps2.h

Source group: `group-002028-58a223526bd9`
Grouped report: `Docs/researches/groups/group-002028-58a223526bd9_research.md`

## `sources/bpf-next/drivers/input/mouse/touchkit_ps2.h`
- Purpose: minimal public declaration for the TouchKit PS/2 detector.
- Important symbols/config: `touchkit_ps2_detect()` prototype only.
- Dependencies/integration/risk: used by surrounding `psmouse` detection tables elsewhere; no local logic risk beyond keeping prototype/signature aligned with implementation.
