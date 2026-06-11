# Research: sources/binutils-gdb/gdb/rs6000-lynx178-tdep.c

Source group: `group-000350-96c61ca2b844`
Grouped report: `Docs/researches/groups/group-000350-96c61ca2b844_research.md`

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
