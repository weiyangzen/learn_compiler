# Research: sources/bpf-next/include/linux/tsm-mr.h

Source group: `group-003819-d0334657b6fa`
Grouped report: `Docs/researches/groups/group-003819-d0334657b6fa_research.md`

## `sources/bpf-next/include/linux/tsm-mr.h`
- Purpose: confidential-computing measurement-register abstraction, mainly for sysfs exposure and update hooks.
- Important symbols/configuration: `struct tsm_measurement_register` describes one MR with name, cached value, flags, and optional hash algorithm; flag set includes readability, writability, liveness, and “no hash”. `struct tsm_measurements` bundles an MR array with `refresh` and `write` callbacks. `TSM_MR_()` macro fills common hash-backed fields.
- Dependencies: `crypto/hash_info.h` for digest sizes and `enum hash_algo`.
- Integration role: common representation for architecture-specific measurement registers used by TSM code to build sysfs attribute groups.
- Risks: lifetime requirements are explicit: `mr_name` and `mr_value` must remain valid while in use; live registers require cache refresh discipline; `write()` semantics are architecture-defined and not always simple overwrite.
- Study notes: `tsm_mr_create_attribute_group()`/`_free_attribute_group()` are the key consumers of this metadata.
