# Research: sources/bpf-next/drivers/misc/ocxl/sysfs.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/ocxl/sysfs.c`
- Purpose: creates per-AFU sysfs attributes and a binary `global_mmio_area` file with read and mmap support.
- Important symbols: text attrs `global_mmio_size`, `pp_mmio_size`, `afu_version`, `contexts`, `reload_on_reset`; bin attr `global_mmio_area`; `global_mmio_fault()` and `global_mmio_mmap()`.
- Dependencies: `ocxl_file_info`, `ocxl_afu`, config get/set helpers, MMIO physical base fields `global_mmio_start/global_mmio_ptr`.
- Integration role: user-visible inspection/control plane for AFU properties and direct mapping of global MMIO.
- Risks: `global_mmio_read()` bounds-checks only `off`, not `off + count`, so it can over-read beyond the declared MMIO size. `contexts_show()` reads `pasid_count` without locking. Mapping exposes raw PFNs with uncached protection, so correctness depends on upstream resource setup.
- Study notes: `reload_on_reset` bridges to PCI config helpers; bin-attr mmap is the most security-sensitive surface here.
