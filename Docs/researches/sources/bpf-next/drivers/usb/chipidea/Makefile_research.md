# Research: sources/bpf-next/drivers/usb/chipidea/Makefile

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/Makefile`
- Purpose: object composition for the ChipIdea subtree.
- Important symbols: `CFLAGS_trace.o := -I$(src)` for trace header discovery, `ci_hdrc-y := core.o otg.o debug.o ulpi.o`, optional additions for `udc.o`, `trace.o`, `host.o`, `otg_fsm.o`, and glue modules.
- Dependencies/integration: maps Kconfig symbols to final built objects and separate glue-driver modules.
- Risks/study notes: trace compilation needs the include-path override because `define_trace.h` reincludes local headers. The core object list shows the subsystem split: generic core plus optional host/gadget/OTG FSM.
