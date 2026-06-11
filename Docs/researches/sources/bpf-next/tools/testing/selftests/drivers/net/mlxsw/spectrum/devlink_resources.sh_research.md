# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/devlink_resources.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/devlink_resources.sh`
- Purpose: exercises KVD devlink resource management on Spectrum: named profile application, minimizing individual partitions, and maximizing them near their computed limits.
- Key symbols/config: `profiles_test`, `resources_min_test`, `resources_max_test`; uses `devlink_resource_get ... size_min`, `devlink_resource_size_set`, and reload/restore cycles, with an explicit skip for exact-max `hash_single`/`hash_double`.
- Dependencies / study notes / risks: sources `lib.sh` and `devlink_lib_spectrum.sh`; cleanup restores saved defaults. The “almost maximize” step and explicit skip comment show known edge instability around exact hash partition maxima.
