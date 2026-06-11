# Research: sources/bpf-next/drivers/video/fbdev/nvidia/nv_type.h

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/nvidia/nv_type.h`
- Purpose: core type and bitfield definition header for the NVIDIA driver.
- Important symbols: architecture constants `NV_ARCH_*`; bitfield helper macros `BITMASK`, `SetBF`, `GetBF`, `SetBitField`; register counts `NUM_*_REGS`; structs `nvidia_i2c_chan`, `RIVA_HW_STATE`, `riva_regs`, and the main per-device state `struct nvidia_par`.
- Dependencies: fbdev types, I2C types, VGA state, and all driver translation units.
- Integration role: defines the driver’s in-memory ABI. `nvidia_par` is the shared state hub covering saved modes, MMIO block pointers, display policy, DMA ring bookkeeping, I2C buses, and cursor/backlight-related data.
- Risks: bitfield macros use unusual token tricks and assume expressions like `4:0`; wrong usage would be fragile; `pseudo_palette[16]` in `struct nvidia_par` matches directcolor needs, whereas some other drivers size differently.
- Study notes: read `RIVA_HW_STATE` and `nvidia_par` before tracing mode programming; most cross-file data flow becomes clear once these layouts are known.
