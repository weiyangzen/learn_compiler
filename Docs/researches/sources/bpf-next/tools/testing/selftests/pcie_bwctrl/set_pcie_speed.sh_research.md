# Research: sources/bpf-next/tools/testing/selftests/pcie_bwctrl/set_pcie_speed.sh

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pcie_bwctrl/set_pcie_speed.sh`
Purpose: steps a chosen cooling device through states and verifies corresponding PCIe link speed strings. Important symbols/configuration: `PCIELINKSPEED[]`, `statefile`, `maxfile`, `linkspeedfile`, `set_state()`, and `cleanup_skip()` trap that restores the original state on exit. Dependencies/integration: expects the cooling state index to map directly to `PCIELINKSPEED[maxstate-state]`, and uses sysfs writes plus a `sleep 1` settling delay before reading back speed. Risks/study notes: the string mapping is rigid, so platform-specific link-speed formatting differences would cause false failures; the cleanup path exits with `ksft_skip`, which is unusual but intended for interrupted runs.
