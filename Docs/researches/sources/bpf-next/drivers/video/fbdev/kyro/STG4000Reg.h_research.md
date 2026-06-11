# Research: sources/bpf-next/drivers/video/fbdev/kyro/STG4000Reg.h

Source group: `group-003486-96ba64e16169`
Grouped report: `Docs/researches/groups/group-003486-96ba64e16169_research.md`

## `sources/bpf-next/drivers/video/fbdev/kyro/STG4000Reg.h`
- Purpose: register layout, bit helpers, and small enums for the STG4000/Kyro hardware blocks.
- Important symbols: `STG_WRITE_REG`/`STG_READ_REG`; bit-clearing macros; enums for LUT usage, primary pixel format, overlay blend mode, and overlay pixel format; giant `STG4000REG` struct defining MMIO register layout.
- Dependencies: kernel MMIO helpers when building in-kernel.
- Integration role: this is the hardware ABI layer shared by all Kyro helper modules.
- Risks/study notes: several macros mutate caller-local variables named `tmp`/`usTemp`, which is brittle and easy to misuse. `CLEAR_BITS_FRM_TO` loops one bit at a time instead of using masks. The giant C struct assumes exact register spacing and 32-bit alignment.
