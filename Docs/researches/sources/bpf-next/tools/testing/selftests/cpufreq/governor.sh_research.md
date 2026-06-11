# Research: sources/bpf-next/tools/testing/selftests/cpufreq/governor.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/cpufreq/governor.sh`
Purpose: governor-oriented helpers for discovering, switching, backing up, restoring, and stress-cycling cpufreq governors. Important symbols: `find_gov_directory()`, `find_current_governor()`, `backup_governor()`, `restore_governor()`, `switch_governor()`, `switch_show_governor()`, `call_for_each_governor()`, and `shuffle_governors_for_all_cpus()`. Dependencies: sourced `cpu.sh` and `cpufreq.sh`, sysfs governor files and optional governor-specific subdirectories. Integration role: shared utility layer for both basic governor coverage and module/special race tests. Risks: backup state is stored in global `CUR_GOV`/`CUR_FREQ`, so concurrent use would collide; `switch_show_governor()` assigns `cur_gov=find_current_governor` without command substitution, likely a latent shell bug if that variable were later used. Study notes: governor-specific file inspection is skipped for simple governors like `userspace`, `powersave`, and `performance`.
