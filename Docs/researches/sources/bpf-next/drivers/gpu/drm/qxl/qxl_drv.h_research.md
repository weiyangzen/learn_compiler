# Research: sources/bpf-next/drivers/gpu/drm/qxl/qxl_drv.h

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_drv.h`
- Central internal header defining driver-private structs, constants, and cross-file function prototypes.
- Important symbols: `struct qxl_bo`, `struct qxl_release`, `struct qxl_device`, `QXL_INTERRUPT_MASK`, `qxl_bo_physical_address()`, and subsystem APIs spanning display, releases, GEM, IRQ, PRIME, TTM, and ioctls.
- Dependencies: DRM core/TTM headers, `drm/qxl_drm.h` UAPI, and the binary ABI header `qxl_dev.h`.
- Integration role: shared contract binding the whole driver together; nearly every `.c` file includes it.
- Risks/study notes: `qxl_bo_physical_address()` has an inline TODO noting unsynchronized reads of `bo->tbo.resource->start`; many fields have implicit locking contracts documented only by comments.
