# Research: sources/bpf-next/drivers/xen/grant-dma-ops.c

Source group: `group-003519-4a06e1c11b58`
Grouped report: `Docs/researches/groups/group-003519-4a06e1c11b58_research.md`

## `sources/bpf-next/drivers/xen/grant-dma-ops.c`
Purpose: special DMA mapping ops for Xen frontends, representing grant refs as DMA addresses so backends can access guest memory through grant-table permissions.

Important symbols/configuration:
- `struct xen_grant_dma_data` stores backend domid and a permanent `broken` flag if grant teardown fails.
- `XEN_GRANT_DMA_ADDR_OFF` marks DMA addresses that are actually encoded grant refs.
- `xen_grant_dma_alloc/free` and `xen_grant_dma_map_phys/unmap_phys` grant or revoke access page-by-page.
- `xen_grant_init_backend_domid()` infers the backend domid from DT `iommus`/`iommu-map`, or falls back to dom0 in some non-initial-domain cases.

Dependencies:
- Xen grant-table alloc/free/access APIs.
- Linux DMA-map ops, SG APIs, OF, PCI, and virtio helpers.
- Device-private metadata stored in a global xarray keyed by `struct device *`.

Integration role:
- Installed onto frontend devices by `xen_grant_setup_dma_ops()`, reached through `xen_virtio_restricted_mem_acc()`.
- Acts like a software IOMMU: backends receive grant refs instead of physical DMA bus addresses.

Risks:
- If `gnttab_end_foreign_access_ref()` fails during unmap/free, device is marked permanently broken and future mappings fail.
- Only supports a 64-bit DMA mask (`dma_supported`).
- Address encoding assumes consumers know the top-bit convention and Xen page granularity.

Study notes:
- The distinction between `alloc/free` and `map_phys/unmap_phys` mirrors the Linux DMA API split between owned DMA buffers and transient mappings.
- The DT lookup path is key: this file’s runtime behavior depends heavily on firmware/device-tree metadata.
