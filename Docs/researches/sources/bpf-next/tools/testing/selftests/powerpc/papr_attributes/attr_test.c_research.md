# Research: sources/bpf-next/tools/testing/selftests/powerpc/papr_attributes/attr_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/papr_attributes/attr_test.c`
Sniff test for `/sys/firmware/papr/energy_scale_info`: enumerates numeric subdirectories, classifies expected IDs with `value_type()`, and ensures `desc`, `value`, and where applicable `value_desc` exist and are non-empty. Dependencies are sysfs layout and `utils.h`; risk is intentionally shallow validation, since it checks presence/content but not semantic correctness of attribute values.
