# Research: sources/bpf-next/arch/mips/kernel/mips-cm.c

Source group: `group-000787-97323aa76301`
Grouped report: `Docs/researches/groups/group-000787-97323aa76301_research.md`

## `sources/bpf-next/arch/mips/kernel/mips-cm.c`
Purpose: support for the MIPS Coherence Manager: discovery, base mapping, other-core access locking, error decoding/reporting, and cluster helper logic.

Key symbols/configuration: globals `mips_gcr_base`, `mips_cm_l2sync_base`, `mips_cm_is64`, `mips_cm_is_l2_hci_broken`; probing via `mips_cm_phys_base()`, `mips_cm_probe()`, `mips_cm_probe_l2sync()`, property quirk `mips_cm_update_property()`, locking APIs `mips_cm_lock_other()`/`unlock_other()`, and `mips_cm_error_report()`.

Dependencies/integration: depends on GCR register accessors, device tree, CPS/SMP topology helpers, per-CPU spinlocks, and CPU feature control such as MMID disable.

Risks/study notes: CM revision matters throughout; CM2 and CM3 use different addressing, lock scope, and error formats. `mips_cm_error_report()` is mainly a decoder/printer but also re-primes the hardware cause register, so it is part of recovery flow.
