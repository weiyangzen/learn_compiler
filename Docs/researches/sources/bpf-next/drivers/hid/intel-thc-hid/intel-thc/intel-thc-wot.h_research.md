# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-wot.h

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-wot.h`
Purpose: small header for THC wake-on-touch state and APIs.

Important symbols/configuration: `struct thc_wot` with `gpio_irq` and `gpio_irq_wakeable`, plus declarations for `thc_wot_config()` / `thc_wot_unconfig()`.

Dependencies: basic types, GPIO consumer header, forward declaration of `struct thc_device`.

Integration role: lets the THC device object carry wake-related state without coupling the main device header to ACPI internals.

Risks: minimal; semantics are simple, but the comment typo “workable” should be read as wake-capable.

Study notes: this is purely bookkeeping; the behavior lives in [`intel-thc-wot.c`](#).
