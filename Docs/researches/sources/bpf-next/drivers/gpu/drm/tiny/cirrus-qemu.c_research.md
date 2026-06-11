# Research: sources/bpf-next/drivers/gpu/drm/tiny/cirrus-qemu.c

Source group: `group-001815-67cc0dbd726a`
Grouped report: `Docs/researches/groups/group-001815-67cc0dbd726a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tiny/cirrus-qemu.c`
- Purpose: DRM driver for QEMU/Xen-emulated Cirrus VGA, using direct VGA/Cirrus register programming plus shmem shadow buffers copied into VRAM.
- Important symbols/config: `struct cirrus_device` stores VRAM/MMIO mappings and a simple single-pipe DRM topology. Core hardware routines are `cirrus_mode_set()`, `cirrus_format_set()`, and `cirrus_pitch_set()`. Limits are hard-coded with `CIRRUS_MAX_PITCH` and `CIRRUS_VRAM_SIZE`.
- Dependencies: PCI resource mapping, VGA/Cirrus sequencer/CRTC/GFX register accessors, DRM atomic/shadow-plane helpers, vblank timer support, and fbdev shmem helpers.
- Integration role: Probe maps BAR0 as VRAM and BAR1 as MMIO, initializes mode config and pipeline, then registers the DRM device. Atomic updates reprogram format/pitch when framebuffer characteristics change and copy damaged regions into VRAM.
- Risks/study notes: The mode programming comment explicitly says it is minimal/emulation-oriented and likely insufficient for real hardware. Supported scanout formats are only `RGB565`, `RGB888`, and `XRGB8888`. Validation rejects pitches beyond both controller and VRAM capacity, but there is no EDID path; connector modes are synthetic up to configured maxima.
