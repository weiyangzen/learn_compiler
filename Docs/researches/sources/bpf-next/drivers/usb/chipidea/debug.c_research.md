# Research: sources/bpf-next/drivers/usb/chipidea/debug.c

Source group: `group-003400-8f4f75bacc63`
Grouped report: `Docs/researches/groups/group-003400-8f4f75bacc63_research.md`

## `sources/bpf-next/drivers/usb/chipidea/debug.c`
- Purpose: debugfs inspection/control surface for ChipIdea devices.
- Important symbols: show/write handlers for `device`, `port_test`, `qheads`, `requests`, `otg`, and `registers`; exported helpers `dbg_create_files()` and `dbg_remove_files()`.
- Dependencies/integration: depends on internal controller/queue-head/request layouts from `ci.h` and gadget structures from `udc.h`; wired from core probe/remove.
- Risks/study notes: `qheads` and `requests` dump raw DMA-oriented state and assume gadget mode. Register dumping refuses access while `ci->in_lpm` to avoid touching gated registers.
