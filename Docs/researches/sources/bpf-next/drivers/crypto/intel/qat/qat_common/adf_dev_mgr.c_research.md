# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dev_mgr.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dev_mgr.c`
Global device registry and ID allocator. It tracks PFs/VFs in `accel_table`, maintains stable-ish VF fake IDs through `vf_id_map`, allocates device IDs, handles attach/detach bookkeeping, exposes lookup helpers by PCI device or id, and implements refcount-based `adf_dev_get()/put()` plus status checks. Dependencies are the common device struct and config constants. Integration role: all probe/remove, ioctl lookup, and PF/VF association depend on this singleton manager. Risks/study notes: VF ID remapping is nontrivial and can shift fake IDs when VFs attach/detach; locking is global; state-lock lifetime is owned here.
