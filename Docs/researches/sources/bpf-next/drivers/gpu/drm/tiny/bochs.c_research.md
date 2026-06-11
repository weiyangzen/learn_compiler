# Research: sources/bpf-next/drivers/gpu/drm/tiny/bochs.c

Source group: `group-001815-67cc0dbd726a`
Grouped report: `Docs/researches/groups/group-001815-67cc0dbd726a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tiny/bochs.c`
- Purpose: DRM driver for bochs/qemu stdvga VBE DISPI devices, exposing a single virtual display pipeline backed by shmem shadow buffers copied into VRAM.
- Important symbols/config: `struct bochs_device` tracks MMIO/ioport access, framebuffer aperture, current mode geometry, and full DRM objects. Module params `modeset`, `defx`, `defy` influence enablement and fallback preferred mode. Hardware interface centers on `bochs_dispi_*()` and VBE register constants.
- Dependencies: PCI BAR probing, aperture eviction, optional EDID blob read from MMIO, GEM shmem shadow-plane helpers, vblank timer helpers, and fbdev shmem setup. Endianness support uses QEMU extension register block at `mmio+0x600`.
- Integration role: `bochs_hw_init()` claims/registers VRAM and DISPI control space; `bochs_kms_init()` builds plane/CRTC/encoder/connector objects; atomic plane updates copy only damage rectangles into mapped VRAM then program scanout offset/format.
- Risks/study notes: Mode validation is memory-based, not monitor-based. Shadow updates always scan out from VRAM offset 0, so partial copy correctness depends entirely on damage tracking and memcpy offsets. Endianness switching only supports `XRGB8888` and `BGRX8888`. EDID availability is opportunistic and bounded to the pre-VGA MMIO area.
