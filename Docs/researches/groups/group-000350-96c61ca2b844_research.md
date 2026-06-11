## `sources/binutils-gdb/gdb/rs6000-aix-tdep.c`
Purpose: AIX-specific PowerPC/RS6000 GDB target support. It wires OSABI initialization, signal-frame unwinding, core-file register decoding, inferior-call ABI handling, function-descriptor conversion, software single-step emulation, and AIX shared-library metadata export.

Important symbols/configuration:
- Signal-frame constants: `SIG_FRAME_*` and `AIX_TEXT_SEGMENT_BASE` encode hardcoded AIX stack/signal layout assumptions for 32/64-bit processes.
- Regset support: `rs6000_aix_vrreg_offset`, `rs6000_aix_vrregset`, `rs6000_aix_vsxregset`, `rs6000_aix32_reg_offsets`, `rs6000_aix64_reg_offsets`, plus supply/collect helpers for GPR/FPR/Altivec/VSX state.
- Unwinding: `aix_sighandle_frame_cache`, `aix_sighandle_frame_sniffer`, and `aix_sighandle_frame_unwind` detect trampoline-like signal frames by low PC values and reconstruct saved `pc`, `sp`, and `lr`.
- Inferior calls/returns: `rs6000_push_dummy_call` and `rs6000_return_value` implement the AIX PPC calling convention, including structure-return in `r3`, FP args in FPRs, vector returns in `VR2`, TOC setup via `solib_aix_get_toc_value`, and stack reservation/alignment rules.
- Function pointers: `rs6000_convert_from_func_ptr_addr` handles RS/6000 function descriptors by dereferencing non-code pointers and validating the resolved address is in executable section space.
- Stepping: `branch_dest` and `rs6000_software_single_step` emulate single-step because AIX lacks `PT_STEP`; includes prefixed-instruction length handling and special cases for signal returns/system calls.
- Shared-library XML: `ld_info_desc`, `ld_info`, `rs6000_aix_extract_ld_info`, `rs6000_aix_shared_library_to_xml`, `rs6000_aix_ld_info_to_xml`, and `rs6000_aix_core_xfer_shared_libraries_aix` decode AIX `ld_info` blobs and expose them in `library-list-aix` XML.
- OSABI registration: `rs6000_aix_osabi_sniffer`, `rs6000_aix_init_osabi`, and `INIT_GDB_FILE` attach all AIX behaviors to XCOFF RS6000/PowerPC arches.

Dependencies:
- Core GDB arch/runtime APIs: `regcache`, `frame_unwind`, `trad-frame`, `target`, `infcall`, `value`, `objfiles`, `solib`, `breakpoint`.
- PowerPC target helpers from `ppc-tdep.h`: register numbering, greg/fpreg pack/unpack, atomic-sequence handling, floating-point capability.
- AIX/XCOFF-specific support: `xcoffread.h`, `solib-aix.h`.
- BFD section inspection for `.reg`, `.aix-vmx`, `.aix-vsx`, `.ldinfo`.

Integration role:
- This is the main per-OSABI adaptation layer between generic PPC GDB logic and AIX runtime/core-file/loader conventions.
- It exports `rs6000_aix_ld_info_to_xml` for reuse elsewhere and installs architecture hooks through `set_gdbarch_*`.

Risks:
- Many ABI offsets are experimentally derived or hardcoded; kernel/runtime layout changes would silently break unwinding or regset decoding.
- `rs6000_aix_supply_vsxregset`/`collect_vsxregset` use offset `0` for single-register access, so callers must pass a buffer already positioned to that register; misuse would read/write the wrong slot.
- `branch_dest` uses low-address heuristics (`< AIX_TEXT_SEGMENT_BASE`) to detect signal/syscall cases; unusual mappings could confuse stepping.
- `rs6000_push_dummy_call` manually serializes ABI details, including integer extension and stack writes; subtle type/layout mismatches are easy.
- Shared-library XML parsing trusts in-buffer null-terminated filename/member strings and iterates by `ldi.next`; malformed blobs could be problematic if upstream validation is weak.

Study notes:
- Compare AIX and Lynx178 `push_dummy_call`/`return_value` paths to isolate ABI differences.
- The `ld_info_desc` tables are the key to understanding 32/64-bit loader metadata decoding.
- `rs6000_aix_init_osabi` is the summary entry point: it shows exactly which gdbarch behaviors AIX overrides from generic PPC support.

## `sources/binutils-gdb/gdb/rs6000-aix-tdep.h`
Purpose: Minimal public declaration header for AIX-specific shared-library XML conversion.

Important symbols/configuration:
- Declares `rs6000_aix_ld_info_to_xml(struct gdbarch *, const gdb_byte *, gdb_byte *, ULONGEST, ULONGEST, int)`.

Dependencies:
- Relies on GDB core types being visible before inclusion: `gdbarch`, `gdb_byte`, `ULONGEST`.

Integration role:
- Allows other GDB code to reuse the AIX `ld_info` to XML conversion routine without exposing the rest of `rs6000-aix-tdep.c`.

Risks:
- The header exports only one function, so consumers must already understand buffer ownership and the `close_ldinfo_fd` behavior from implementation/comments.
- No forward comments about XML schema or `ldi_buf` format beyond the function name.

Study notes:
- This header confirms the `ld_info` XML conversion is intended as cross-file API surface; everything else in the `.c` file is internal.

## `sources/binutils-gdb/gdb/rs6000-lynx178-tdep.c`
Purpose: LynxOS-178/XCOFF-specific PowerPC GDB target support, focused on OSABI detection plus inferior-call and return-value ABI handling.

Important symbols/configuration:
- `rs6000_lynx178_push_dummy_call`: implements PPC call setup for Lynx178. It is structurally close to the AIX version but lacks AIX-specific TOC handling and uses `align_down`/`align_up` helpers plus fixed 32-bit style stack slot math like `sp + 24 + (ii * 4)`.
- `rs6000_lynx178_return_value`: implements returned-value ABI, including vector return in `VR2`, FP returns in `FPR1`, scalar returns in `GPR3`, and 8-byte split return in `GPR3:GPR4`.
- `rs6000_lynx178_osabi_sniffer`: distinguishes Lynx178 from AIX by requiring XCOFF flavor and exactly zero import files.
- `rs6000_lynx178_init_osabi` and `INIT_GDB_FILE`: register Lynx178 hooks and set `long double` width.

Dependencies:
- Generic GDB ABI/call machinery: `regcache`, `infcall`, `value`, `gdbtypes`.
- PPC-specific helpers from `ppc-tdep.h`.
- XCOFF inspection via `xcoffread.h`.
- Floating-point conversion via `target-float.h`.

Integration role:
- Acts as a smaller sibling of the AIX target file: it plugs only the ABI pieces Lynx178 needs and leaves out AIX-only concerns such as signal trampolines, core regsets, shared libraries, function descriptors, and software stepping.

Risks:
- The call ABI code duplicates much of AIX’s logic; divergence over time could introduce subtle behavioral inconsistencies.
- Integer arguments smaller than register width are copied with `memcpy` rather than explicit extension in register-argument setup, unlike the AIX version’s integer-extension path.
- Stack argument offsets are hardcoded around 4-byte slots and `24` bytes of fixed frame area; portability to 64-bit or ABI variants is not visible here.

Study notes:
- The OSABI sniffer comment states the decisive distinction from AIX: no shared libraries/import files on Lynx178.
- Best read as a reduced variant of the AIX file: compare only the overlapping ABI routines to understand what Lynx178 intentionally omits.
