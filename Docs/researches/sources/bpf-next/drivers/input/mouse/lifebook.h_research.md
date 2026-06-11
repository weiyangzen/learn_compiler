# Research: sources/bpf-next/drivers/input/mouse/lifebook.h

Source group: `group-002027-2b4e6041a859`
Grouped report: `Docs/researches/groups/group-002027-2b4e6041a859_research.md`

## `sources/bpf-next/drivers/input/mouse/lifebook.h`
Purpose: public entry points and module-init hook for the Lifebook driver. Important symbols are `lifebook_detect()`, `lifebook_init()`, and `lifebook_module_init()` under `CONFIG_MOUSE_PS2_LIFEBOOK`. Integration role: `psmouse-base.c` calls `lifebook_module_init()` at module init and uses the detect/init hooks in its protocol table. Study note: the header is intentionally thin; most machine-specific behavior lives in DMI tables inside the C file.
