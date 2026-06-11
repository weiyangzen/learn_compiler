# Research: sources/bpf-next/drivers/char/ipmi/kcs_bmc_serio.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_serio.c`
- Purpose: serio adapter over a KCS BMC device, exposing host-written KCS bytes as serio interrupts.
- Important symbols: `struct kcs_bmc_serio` couples a `kcs_bmc_client` with a dynamically created `struct serio`; event callback reads KCS status/data and feeds `serio_interrupt()`.
- Integration role: registers as a `kcs_bmc_driver`; each KCS device gets a serio port with `SERIO_8042` type. `open()`/`close()` claim and release the KCS device.
- Dependencies: serio subsystem plus KCS BMC core/client APIs.
- Risks/study notes: it only handles IBF-driven input path; no richer protocol translation is done. Port allocation uses raw `kzalloc` because serio owns the lifetime.
