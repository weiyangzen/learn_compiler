# Research: sources/binutils-gdb/bfd/vms-misc.c

Source group: `group-000151-d8e97d1026cd`
Grouped report: `Docs/researches/groups/group-000151-d8e97d1026cd_research.md`

## `sources/binutils-gdb/bfd/vms-misc.c`
- Purpose: shared VMS utility layer for string extraction, record-buffered output, optional debug dumping, host/VMS record-format conversion, module-name derivation, and VMS time conversions.
- Important symbols/configuration: `VMS_DEBUG` gates `_bfd_vms_debug` and `_bfd_hexdump`. `_bfd_vms_save_sized_string` and `_bfd_vms_save_counted_string` normalize VMS string encodings into BFD-owned memory. The `struct vms_rec_wr` helpers `_bfd_vms_output_*` build variable-length VMS records and subrecords with explicit alignment.
- Record output flow: `_bfd_vms_output_begin`/`_bfd_vms_output_begin_subrec` reserve type+length fields; `_bfd_vms_output_align` pads to `recwr->align`; `_bfd_vms_output_end_subrec` fixes subrecord length; `_bfd_vms_output_end` writes first the VMS VAR-format length word and then the full record payload, padding to even byte count if needed.
- VMS host integration: under `#ifdef VMS`, `vms_convert_to_var` and `_bfd_vms_convert_to_var_unix_filename` call VMS runtime/system services to switch file record format to VAR after output. This is platform-specific and isolated behind conditional compilation.
- Naming/time helpers: `vms_get_module_name` strips VMS and Unix path syntax, strips suffix/version, optionally uppercases, and truncates to 31 chars. `vms_time_to_time_t`, `vms_time_t_to_vms_time`, `vms_rawtime_to_time_t`, `vms_get_time`, and `vms_raw_get_time` convert between Unix `time_t` and VMS 64-bit 100ns timestamps without assuming native 64-bit arithmetic everywhere.
- Dependencies: uses BFD allocation and byte-order helpers, `safe-ctype` for case conversion, optional VMS system headers/runtime calls, and declarations shared through `vms.h`.
- Integration role: support code used by multiple VMS backends; in this subset, `vms-lib.c` directly relies on its time and module-name helpers.
- Risks: several output helpers assume callers manage buffer bounds correctly via `_bfd_vms_output_check`; the functions themselves do not enforce hard bounds before writes. `vms_time_to_time_t` clamps underflow/overflow to `0`, which collapses error and epoch-adjacent values together. `vms_get_module_name` uses `strdup`, so ownership differs from BFD-allocated strings elsewhere.
- Study notes: the record writer is the most reusable abstraction here; pair it with `vms.h`’s `MAX_OUTREC_SIZE`/alignment constants and then compare with `vms-lib.c`’s archive writer, which does lower-level block writing instead of using this helper set.
