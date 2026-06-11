# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/resource_scale.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/resource_scale.sh`
- Purpose: Spectrum-1 resource-scale orchestrator that repeats multiple scale helpers under each KVD profile, including optional traffic checks after successful allocation.
- Key symbols/config: loops `for profile in $KVD_PROFILES` and `for should_fail in 0 1`; dynamically sources `${current_test}_scale.sh` and invokes shared naming hooks just like the Spectrum-2 orchestrator.
- Dependencies / study notes / risks: sources `lib.sh`, `tc_common.sh`, and `devlink_lib_spectrum.sh`; cleanup restores KVD defaults instead of unconditional reload. This file shows that Spectrum-1 scale results are profile-dependent, unlike the Spectrum-2 runner.
