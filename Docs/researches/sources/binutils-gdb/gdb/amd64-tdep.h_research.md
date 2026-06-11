# Research: sources/binutils-gdb/gdb/amd64-tdep.h

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/amd64-tdep.h`
- Defines the AMD64 target contract used across GDB: the canonical `amd64_regnum` numbering, `AMD64_NUM_GREGS`, and `AMD64_NUM_REGS`.
- The register enum is ABI-sensitive and intentionally preserves deprecated MPX slots so later register numbers stay stable for older gdbservers; that stability concern is a key integration constraint.
- Declares ABI/bootstrap hooks such as `amd64_init_abi`, `amd64_x32_init_abi`, `amd64_target_description`, displaced-stepping helpers, and FXSAVE/XSAVE supply/collect entry points used by native/core/remote code.
- Exposes cross-file dependencies on `i386-tdep.h`, `infrun.h`, `regcache`, and OS-specific offset tables from `amd64-linux-tdep.c`, `amd64-netbsd-tdep.c`, and `amd64-obsd-tdep.c`.
- Study note: this header is the numbering/source-of-truth layer; any change here propagates into register maps, target descriptions, core note layouts, and remote protocol compatibility.
