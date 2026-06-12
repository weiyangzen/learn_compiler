# Research: sources/gcc/gcc/vmsdbg.h

## Purpose
`vmsdbg.h` defines the record codes, pseudo-layout structs, and size constants used by GCC's VMS debug-info emitter. It is a format description header rather than a serialization engine: the comments explicitly state that GCC writes fields manually and that the structs only approximate the actual packed output.

## Important APIs/Data Structures
- Record type enum `DST_DTYPE` with codes such as `DST_K_MODBEG`, `DST_K_RTNBEG`, `DST_K_LINE_NUM`, and `DST_K_SOURCE`.
- Common `DST_HEADER` plus `DST_K_DST_HEADER_SIZE`.
- Language enum `DST_LANGUAGE` with entries for Fortran, C, Ada, unknown, and C++.
- Record description structs and size macros:
  - `DST_MODULE_BEGIN`, `DST_MODULE_END`, `DST_MB_TRLR`
  - `DST_ROUTINE_BEGIN`, `DST_ROUTINE_END`
  - `DST_BLOCK_BEGIN`, `DST_BLOCK_END`
  - `DST_LINE_NUM_HEADER`, `DST_PCLINE_COMMANDS`
  - `DST_SOURCE_CORR`, `DST_SRC_COMMAND`, `DST_SRC_CMDTRLR`
  - `DST_PROLOG`
- Command/code constants for PC-line correlation and source correlation, such as `DST_K_SET_ABS_PC`, `DST_K_DELTA_PC_L`, `DST_K_SRC_DECLFILE`, `DST_K_SRC_SETLNUM_L`, and `DST_K_SRC_DEFLINES_W`.
- Version constants `DST_K_VERSION_MAJOR` and `DST_K_VERSION_MINOR`.

## Control Flow
The header has no runtime control flow. Its main behavioral role is to define the binary schema that `vmsdbgout.cc` follows:
1. Higher-level code chooses a record kind and fills logical fields.
2. Emission code writes each field explicitly, using the size macros here rather than relying on C struct packing.
3. Command constants determine how line and source-correlation streams are encoded.

## Dependencies
- Uses standard integer and bitfield types plus GCC's `ENUM_BITFIELD` macro.
- Consumed directly by `vmsdbgout.cc`, which includes this header only under `VMS_DEBUGGING_INFO`.

## Integration Points
- Module/routine/block/line/source/prolog records map directly to the writer functions in `vmsdbgout.cc`.
- The command constants for PC-line and source correlation drive the assembly-level encoding emitted into the `.vmsdebug` section.
- Language and version fields are filled from compiler/language state in the emitter.

## Risks
- The file warns that the structs do not necessarily match the packed output in memory. Any future maintainer who writes these structs out directly would produce incorrect debug records on padded ABIs.
- Size macros are part of the format contract; changing them without synchronized emitter changes would corrupt output.
- The header is specialized to VMS debugging semantics and pointer sizes, so casual reuse outside this emitter would be unsafe.

## Test/Build Signals
- No tests or executable code live in this header.
- Build signal is indirect: successful compilation of `vmsdbgout.cc` and correct VMS debug emission depend on these constants matching the emitter's manual serialization logic.

