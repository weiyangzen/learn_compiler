# Research: sources/bpf-next/drivers/char/hw_random/n2-drv.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/n2-drv.c`
Niagara2-family hwrng platform driver for Sun/Oracle systems, with two operating modes: guest/consumer mode that only verifies data reads, and control-domain mode that programs and self-tests the hardware via Sun4v hypervisor RNG calls before registering with the hw_random core. Key symbols are the hypervisor retry wrappers (`n2rng_generic_read_*`, `n2rng_generic_write_control`), control-state builders (`n2rng_control_default`, `n2rng_control_configure_units`), self-test path (`n2rng_control_selftest`, polynomial stepping), and OF match templates selecting chip version and multi-unit support. Risks/study notes: the delayed-work retry counter is a `static int retries` shared across devices/work runs; the driver is tightly coupled to Sun4v HV ABI semantics and physical-address handoff via `__pa()`, so behavior depends heavily on firmware-side contracts.
