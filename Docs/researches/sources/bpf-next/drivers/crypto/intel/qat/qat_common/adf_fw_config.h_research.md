# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_fw_config.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_fw_config.h`
Small shared firmware-object configuration header. Defines `enum adf_fw_objs` and `struct adf_fw_config { ae_mask, obj; }`, which per-generation hw-data files use to describe multi-object firmware layouts. This is the type-level bridge between service policy and AE firmware loading.
