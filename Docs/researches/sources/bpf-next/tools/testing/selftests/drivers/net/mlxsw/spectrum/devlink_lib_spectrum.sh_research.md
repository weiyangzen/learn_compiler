# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/devlink_lib_spectrum.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum/devlink_lib_spectrum.sh`
- Purpose: Spectrum-specific devlink resource helper library, mainly for reading/saving/restoring KVD partition defaults and applying named KVD profiles.
- Key symbols/config: `KVD_DEFAULTS` associative array, `KVD_CHILDREN`, `KVDL_CHILDREN`, `KVD_PROFILES`; functions `devlink_sp_resource_minimize`, `devlink_sp_size_kvd_to_default`, `devlink_sp_read_kvd_defaults`, `devlink_sp_resource_kvd_profile_set`.
- Dependencies / study notes / risks: sources generic `devlink_lib.sh` and `../mlxsw_lib.sh`; gated to Spectrum-1+ by `mlxsw_only_on_spectrum 1`. Profile setters perform `devlink_reload`, so callers must be tolerant of disruptive device resets.
