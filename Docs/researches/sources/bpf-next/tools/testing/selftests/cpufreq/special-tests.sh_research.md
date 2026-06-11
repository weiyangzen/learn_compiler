# Research: sources/bpf-next/tools/testing/selftests/cpufreq/special-tests.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/cpufreq/special-tests.sh`
Purpose: reproducer/stress cases for previously reported cpufreq/governor race and lockdep issues. Important symbols: `simple_lockdep()`, `concurrent_lockdep()`, `governor_race()` via `quick_shuffle()`, and `hotplug_with_updates()` / `hotplug_with_updates_cpu()`. Dependencies: sourced CPU/cpufreq/governor helpers, sysfs governor/frequency files, and `sudo tee` in `quick_shuffle()`. Integration role: optional aggressive stress modes selected from `main.sh` using `sptest1`..`sptest4`. Risks: very high iteration counts, background loops, and concurrent writes can heavily perturb the system; `sudo` inside the script is inconsistent with the suite already requiring root. Study notes: these are explicitly race reproducers rather than deterministic pass/fail logic-heavy tests.
