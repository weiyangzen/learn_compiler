# Research: sources/bpf-next/drivers/char/nwbutton.h

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/nwbutton.h`
- Purpose: private/public header for NetWinder button support.
- Important symbols: configuration macros `NUM_PRESSES_REBOOT`, `BUTTON_DELAY`, `VERSION`; `struct button_callback`; internal prototypes exposed only when `__NWBUTTON_C` is set, external API limited to `button_add_callback()` and `button_del_callback()`.
- Dependencies: relies on `timer_list` and `irqreturn_t` types via including translation unit; not a standalone public header in practice.
- Integration role: shared contract for the driver itself and any other kernel code registering button-sequence callbacks.
- Risks/study notes: mixed internal/external declarations via `__NWBUTTON_C` is an old pattern; `button_init()` is declared but no matching definition is visible in the provided source.
