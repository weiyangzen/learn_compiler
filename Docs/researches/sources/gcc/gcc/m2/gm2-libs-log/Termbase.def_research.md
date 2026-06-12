# Research: sources/gcc/gcc/m2/gm2-libs-log/Termbase.def

## Purpose
`Termbase` exists to initially the read routines from Keyboard and the write routine from Display is assigned to the Read, KeyPressed and Write procedures.

## Important APIs/data structures
- qualified export surface includes ReadProcedure, StatusProcedure, WriteProcedure, AssignRead, AssignWrite, UnAssignRead, UnAssignWrite, Read, ....
- Type layer: `ReadProcedure, WriteProcedure, StatusProcedure`.
- Procedure/API entry points: `AssignRead`, `UnAssignRead`, `Read`, `KeyPressed`, `AssignWrite`, `UnAssignWrite`, `Write`.
- Source comments highlight: `UnAssignRead` Read - reads a single character using the currently active read procedure.; `Read` KeyPressed - returns TRUE if a character is available to be read.; `KeyPressed` AssignWrite - assigns a write procedure for terminal output. Done is set to TRUE if successful. Subsequent Write calls are mapped onto the user supplied procedure. The previous write procedure is uncovered and reused after UnAssignWrite is called.; `UnAssignWrite` Write - writes a single character using the currently active write procedure..

## Control flow
- The interface is organized in source order around `AssignRead, UnAssignRead, Read, KeyPressed, AssignWrite, UnAssignWrite, Write`.
- The declaration order suggests an I/O lifecycle: open or acquire a handle, perform typed reads or writes, then finalize or inspect status through companion routines.
- Commented routines such as `UnAssignRead, Read, KeyPressed, UnAssignWrite` provide the strongest hints about preconditions, result channels, and expected call sequencing.

## Dependencies
- The file declares no direct Modula-2 imports, so its dependencies are implicit in builtins, the runtime, or the eventual implementation module.
- Placement under `gm2-libs-log` ties it to Logitech/PIM compatibility layers rather than the ISO library set.

## Integration points
- `Termbase` sits on a typed I/O boundary: callers import it to translate generic channels, files, or device handles into higher-level text, numeric, or stream operations.
- External code binds to the interface through `AssignRead, UnAssignRead, Read, KeyPressed, AssignWrite, UnAssignWrite, Write` and whatever implementation module or C bridge fulfills those signatures.

## Risks
- Most routines imply external state such as files, channels, sockets, or device tables; errors will often surface through status/result side channels instead of exceptions alone.
- Opaque or underspecified types such as `ReadProcedure, WriteProcedure, StatusProcedure` make correct ownership and lifetime rules dependent on external documentation or the implementation body.
- Several APIs mutate caller-owned storage directly, so buffer sizing and aliasing discipline matter.

## Test/build signals
- The GNU runtime header shows the file ships as part of the GCC/GNU Modula-2 runtime, so successful library builds must keep this contract linkable across supported targets.
- A basic regression harness would at minimum compile a client that imports `Termbase` and touches representative entry points such as `AssignRead, UnAssignRead, Read, KeyPressed, AssignWrite, ...`.
