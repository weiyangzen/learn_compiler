# Research: sources/bpf-next/tools/power/cpupower/utils/helpers/amd.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/helpers/amd.c`
Contains AMD/Hygon-specific helpers for legacy HW P-state decoding, PCI boost-state discovery, and newer `amd-pstate` sysfs/CPPC reporting. Key symbols are `union core_pstate`, `decode_pstates`, `amd_pci_get_num_boost_states`, `amd_pstate_boost_init`, and `amd_pstate_show_perf_and_freq`. It depends on MSR access, libpci, ACPI CPPC helpers, cpufreq sysfs helpers, and the global detected CPU family/capability bits. Integration role is to supply AMD-specific frequency/boost detail to `cpufreq-info.c` and generic boost detection. Risks: bitfield layout assumptions are ABI-sensitive, family-specific formulas are easy to get wrong, and this code is compiled only on x86.
