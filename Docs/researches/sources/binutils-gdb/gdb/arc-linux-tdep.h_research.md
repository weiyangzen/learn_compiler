# Research: sources/binutils-gdb/gdb/arc-linux-tdep.h

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/arc-linux-tdep.h`
- Declares the ARC/Linux regset bridge API used by both native ptrace code and core-file handling.
- `ARC_LINUX_SIZEOF_V2_REGSET` fixes the ARCv2 extra-regset size at three 32-bit registers (`R30`, `R58`, `R59`).
- The four supply/collect functions define the conversion boundary between raw Linux note payloads and GDB regcache state.
- Dependencies are minimal but important: `gdbarch.h`, `regset.h`, and the ARC register-size constant from `arc-tdep.h`.
- Study note: this header is the ABI seam between Linux kernel note layouts and ARC target logic.
