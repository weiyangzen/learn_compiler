# Research: sources/bpf-next/drivers/input/misc/sgi_btns.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/sgi_btns.c`
Polled SGI Indy/O2 volume-button driver with architecture-specific raw button reads hidden behind `button_status()`. `handle_buttons()` implements a small debounce / stability counter (`BUTTONS_COUNT_THRESHOLD`) and emits `MSC_SCAN` plus `KEY_VOLUMEDOWN/UP` on transitions. Dependencies are platform-specific IP22/IP32 register access and input polling. Integration is legacy platform support; the key risk is that only builds for those SGI configs supply `button_status()`, so portability and behavior are tightly bound to arch code.
