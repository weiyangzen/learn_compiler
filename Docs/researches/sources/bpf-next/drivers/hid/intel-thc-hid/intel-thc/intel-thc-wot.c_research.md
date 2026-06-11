# Research: sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-wot.c

Source group: `group-001871-3afe39770e8a`
Grouped report: `Docs/researches/groups/group-001871-3afe39770e8a_research.md`

## `sources/bpf-next/drivers/hid/intel-thc-hid/intel-thc/intel-thc-wot.c`
Purpose: optional Wake-on-Touch setup/teardown using ACPI GPIO wake resources.

Important symbols/configuration: `thc_wot_config()` and `thc_wot_unconfig()`. The code manually registers ACPI GPIO mappings, resolves `"wake-on-touch"` IRQ resources, checks wakeability, and installs/removes a dedicated wake IRQ.

Dependencies: ACPI companion device APIs, PM wake IRQ helpers, and `struct thc_wot` embedded in `struct thc_device`.

Integration role: non-critical add-on around the main THC device. It does not affect core data transfer and intentionally degrades to warnings/no-op if ACPI resources are absent or unusable.

Risks: resource setup is intentionally best-effort and not reference-counted beyond device lifetime; repeated config/unconfig sequencing would need to match caller behavior. Because `_DSD` is absent and the mapping is injected manually, naming mismatches in platform ACPI data would silently disable wake support.

Study notes: the function comment explains the ACPI model mismatch clearly. This file is about platform wake plumbing, not touch transport logic.
