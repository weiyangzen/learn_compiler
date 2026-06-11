# Research: sources/bpf-next/tools/testing/selftests/x86/bugs/common.py

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/bugs/common.py`
- Purpose: shared helper library for x86 bug-mitigation tests, covering sysfs/cmdline/cpuinfo checks, kselftest result formatting, ELF section lookup, patch-site decoding, Capstone setup, and drgn runtime-kernel access.
- Important symbols/config: `read_file`, `cmdline_has_*`, `sysfs_has_*`, `basic_checks_sufficient`, `get_section_info`, `get_patch_sites`, `get_instruction_from_vmlinux`, `check_dependencies_or_skip`.
- Dependencies: `ksft` from `../../kselftest`; optional `elftools`, `capstone`, `drgn`.
- Integration role: centralizes both simple mitigation-status logic and the binary-introspection pieces used by ITS alignment scripts.
- Risks: several helpers assume file reads succeed and return strings, but `sysfs_has()`/`cmdline_has()` can mis-handle `None`; `get_patch_sites()` hardcodes little-endian signed 32-bit entries; runtime kernel symbol lookups assume unstripped debug artifacts.
- Study notes: `basic_checks_sufficient()` short-circuits “Not affected”, obvious “Vulnerable”, and cmdline-off cases before deeper inspection.
