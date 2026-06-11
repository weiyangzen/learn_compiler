# Research: sources/bpf-next/arch/x86/platform/atom/punit_atom_debug.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/platform/atom/punit_atom_debug.c`
- Purpose: debugfs and optional s2idle diagnostic driver exposing Intel Atom Punit-managed North Complex power states.
- Important symbols: `struct punit_device`, SoC-specific device tables (`punit_device_byt`, `..._tng`, `..._cht`), `punit_dev_state_show()`, `punit_s2idle_check()`, and CPU-ID table `intel_punit_cpu_ids`.
- Dependencies/config: debugfs, seq_file, IOSF MBI register reads, CPU model matching, and optional ACPI+suspend hooks for `acpi_register_lps0_dev()`.
- Integration role: purely diagnostic; publishes `debugfs/punit_atom/dev_power_state` and reports devices still stuck in D0 before s2idle.
- Risks/study notes: state decoding is table-driven from raw Punit registers and assumes only the listed CPU families/layouts. The `MIO` device is intentionally ignored in the suspend precheck because it stays on until very late.
