# Research: sources/bpf-next/drivers/iommu/iommufd/vfio_compat.c

Source group: `group-002053-50bc7118f210`
Grouped report: `Docs/researches/groups/group-002053-50bc7118f210_research.md`

## `sources/bpf-next/drivers/iommu/iommufd/vfio_compat.c`
- Purpose: implements VFIO container compatibility on top of iommufd, including a hidden/default compatibility IOAS and emulation of legacy VFIO ioctls.
- Important symbols: `get_compat_ioas()`, `iommufd_vfio_compat_ioas_get_id()`, `iommufd_vfio_compat_ioas_create()`, and `iommufd_vfio_ioas()` manage the context’s `vfio_ioas`; `iommufd_vfio_map_dma()` and `iommufd_vfio_unmap_dma()` translate VFIO DMA map/unmap ABI to `io_pagetable` operations; `iommufd_vfio_set_iommu()` handles VFIO type selection and disables large pages for old `VFIO_TYPE1_IOMMU`.
- ABI and compatibility details: compatibility mode supports `VFIO_GET_API_VERSION`, `VFIO_SET_IOMMU`, `VFIO_CHECK_EXTENSION`, `VFIO_IOMMU_GET_INFO`, `VFIO_IOMMU_MAP_DMA`, and `VFIO_IOMMU_UNMAP_DMA`; unsupported or intentionally unimplemented features return false/`-ENOIOCTLCMD`.
- Dependencies: uses the same IOAS and `io_pagetable` primitives as native iommufd, but wraps them in VFIO UAPI structs and semantics; also inspects attached HWPTs via `ioas->hwpt_list` to answer `VFIO_DMA_CC_IOMMU`.
- Integration role: lets legacy VFIO userspace operate against iommufd-backed state without explicit IOAS IDs, and provides the `/dev/vfio/vfio` compatibility device path when enabled in `main.c`.
- Risks: `IOMMU_VFIO_IOAS_SET` simply swaps `ictx->vfio_ioas` under the object xarray lock and leaves lifetime to normal object refs; old VFIO unmap semantics are emulated by disabling large pages and, in one path, cutting IOVAs before unmap, so correctness depends on those lower helpers.
- Study notes: compare this file with `ioas.c` to see how the same lower-layer map/unmap primitives are adapted to a different userspace ABI and accounting policy.
