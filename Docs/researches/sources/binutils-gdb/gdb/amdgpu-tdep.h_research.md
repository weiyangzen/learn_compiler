# Research: sources/binutils-gdb/gdb/amdgpu-tdep.h

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/amdgpu-tdep.h`
- Defines the AMDGPU per-architecture state container `amdgpu_gdbarch_tdep` and hash/equality helpers for `amd_dbgapi_register_id_t`.
- `amdgpu_gdbarch_tdep` stores breakpoint bytes/size, amd-dbgapi register IDs/properties, name/type caches, DWARF-to-GDB regnum mapping, reverse regnum map, and register-class name mapping.
- The lazy `register_types` cache is important: entries start as `nullptr` and are materialized later because builtin type access is unsafe before full `gdbarch` initialization.
- Exposes only a small public surface: `is_amdgpu_arch` overloads and `get_amdgpu_gdbarch_tdep`, leaving most logic private to `amdgpu-tdep.c`.
- Study note: this header shows that AMDGPU support is intentionally metadata-driven rather than fixed-register-layout-driven, unlike the AMD64/ARC code in this subset.
