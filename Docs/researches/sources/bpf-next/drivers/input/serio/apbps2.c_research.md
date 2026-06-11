# Research: sources/bpf-next/drivers/input/serio/apbps2.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/serio/apbps2.c`
- Purpose: serio driver for the GRLIB APBPS2 core used on some SPARC/embedded systems.
- Important symbols: MMIO register struct `struct apbps2_regs`, ISR `apbps2_isr()`, timed write path `apbps2_write()`, OF probe that reads `freq` and programs the reload register.
- Dependencies: OF/platform APIs, big-endian MMIO helpers, serio core.
- Integration role: one-port PS/2 host adapter backed by GRLIB hardware.
- Risks: reload value depends entirely on DT `freq`; driver clears error bits by writing zero to status, assuming documented semantics; write timeout is busy-wait based.
- Study notes: a clean example of a DT-described serio host with explicit parity/frame propagation to `serio_interrupt()`.
