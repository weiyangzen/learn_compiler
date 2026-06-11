# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_strings.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cfg_strings.h`
Central repository of config section/key names and canonical service strings. Used across probe code, config DB, service parsing, sysfs/debugfs, and user control. Integration role is small but critical because mismatched literals would silently break configuration lookups.
