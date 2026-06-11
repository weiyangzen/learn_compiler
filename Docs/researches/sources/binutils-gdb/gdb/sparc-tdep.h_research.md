# Research: sources/binutils-gdb/gdb/sparc-tdep.h

Source group: `group-000356-3d01dedf4c28`
Grouped report: `Docs/researches/groups/group-000356-3d01dedf4c28_research.md`

## `sources/binutils-gdb/gdb/sparc-tdep.h`
Primary SPARC architecture header. It defines register maps, register-number enums, `sparc_gdbarch_tdep`, `sparc_frame_cache`, public helpers for prologue/frame/window/regset handling, and OS-specific exported maps/hooks used across Solaris/Linux/*BSD files. Integration-wise this is the central shared ABI surface between generic SPARC logic and OS-specific overlays; study note: `r_y_size` in `sparc_gregmap` hints that 32-bit and 64-bit Y/state encodings vary and callers must not assume uniform slot widths.
