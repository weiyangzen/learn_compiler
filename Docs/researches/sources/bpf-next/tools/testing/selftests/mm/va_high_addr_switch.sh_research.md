# Research: sources/bpf-next/tools/testing/selftests/mm/va_high_addr_switch.sh

Source group: `group-004637-4ec490624ac9`
Grouped report: `Docs/researches/groups/group-004637-4ec490624ac9_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/va_high_addr_switch.sh`
- Purpose: wrapper that checks kernel/CPU prerequisites and provisions enough hugepages before running `va_high_addr_switch --run-hugetlb`.
- Important symbols/config: `ksft_skip=4`; architecture-specific checks in `check_supported_x86_64()` and `check_supported_ppc64()` inspect `/proc/config.gz` or `/boot/config-*`, CPU flags/MMU mode, and hugepage availability; `save_nr_hugepages()`/`restore_nr_hugepages()`/`setup_nr_hugepages()` manage `/proc/sys/vm/nr_hugepages`.
- Dependencies/integration: orchestrates the C test binary and depends on runtime kernel config files, `/proc/meminfo`, `/proc/cpuinfo`, and writable hugepage sysctls.
- Risks/study notes: this script mutates system hugepage counts and tries to restore them; failures are intentionally converted into kselftest skip semantics rather than hard failure when the platform cannot support the scenario.
