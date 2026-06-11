# Research: sources/bpf-next/drivers/nvdimm/Kconfig

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/nvdimm/Kconfig`
- **Purpose:** Top-level configuration for libnvdimm and its consumers: PMEM block devices, BTT, PFN/DAX mappings, OF-backed pmem, RAMDAX, test builds, security tests, and key support.
- **Important symbols/config:** `LIBNVDIMM` gates the subsystem and selects `MEMREGION`. `BLK_DEV_PMEM`, `BTT`, `NVDIMM_PFN`, `NVDIMM_DAX`, `OF_PMEM`, `RAMDAX`, `NVDIMM_KEYS`, `NVDIMM_TEST_BUILD`, and `NVDIMM_SECURITY_TEST` control major personalities and infrastructure. Several options are `default LIBNVDIMM`.
- **Dependencies:** Requires 64-bit physical addresses, IOMEM, block layer, and for subfeatures various configs like `ZONE_DEVICE`, `OF`, `ENCRYPTED_KEYS`, `COMPILE_TEST`, `KMSAN`.
- **Integration role:** Defines build-time feature matrix and policy for the NVDIMM subsystem, including whether namespaces can surface as block devices, struct-page-backed PFN devices, or raw DAX devices.
- **Risks:** `NVDIMM_KMSAN` help text highlights a persistent capacity-stranding tradeoff when page metadata is stored in pmem. `RAMDAX` help explicitly warns about stealing 128K metadata space from memmap carveouts.
- **Study notes:** Read this before the Makefile and implementation files to understand which objects are always core vs conditioned on claims, PFN, security, and test infrastructure.
