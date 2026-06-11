# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_kms.c

Source group: `group-001790-a3a92a7bc2b6`
Grouped report: `Docs/researches/groups/group-001790-a3a92a7bc2b6_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_kms.c`
- Purpose: Main DRM/KMS driver glue for device load/unload, open/close, user info ioctl handling, runtime PM setup, VM-per-file setup on Cayman+, and KMS vblank callbacks.
- Important symbols/configuration: `radeon_driver_load_kms` derives bus/PX flags, runs `radeon_device_init` then `radeon_modeset_init`, and enables runtime PM for PX systems; `radeon_info_ioctl` multiplexes many ABI queries from `drm_radeon_info`; `radeon_driver_open_kms/postclose_kms` allocate/free `struct radeon_fpriv` and map/unmap the shared IB pool into per-file VM.
- Dependencies/integration/risk notes: depends on PCI capability probing, ACPI/ATPX, runtime PM, TTM resource managers, command rings, VM, UVD/VCE handle tracking, and many `rdev->config.*` layouts keyed by family. ABI behavior is very family-sensitive and sometimes intentionally quirky (`RADEON_INFO_ACCEL_WORKING` lies for evergreen); several branches trust user-provided request payloads after `copy_from_user`, so request-code stability matters.
