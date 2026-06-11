# Research: sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-trng.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/cznic/turris-omnia-mcu-trng.c`
- Purpose: exposes MCU true random data through the Linux hwrng framework.
- Important symbols: `omnia_trng_read()` waits for `trng_entropy_ready`, reads `OMNIA_CMD_TRNG_COLLECT_ENTROPY`, and returns up to 64 bytes; registration primes the MCU by performing an initial dummy collect.
- Dependencies/config: hwrng subsystem, completions, MCU IRQ helper for `OMNIA_INT_TRNG`.
- Integration role: optional entropy source attached to the MCU core when firmware advertises `OMNIA_FEAT_TRNG`.
- Risks: nonblocking reads return 0 if no completion is pending; IRQ can be lost if someone cleared it and never collected entropy, hence the initial dummy read workaround; reply length byte is trusted up to bounded `min3`.
- Study notes: the init comment explains the firmware/interrupt edge case better than the code structure alone.
