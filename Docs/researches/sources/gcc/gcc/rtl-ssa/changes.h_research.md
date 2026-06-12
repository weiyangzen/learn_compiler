# Research: sources/gcc/gcc/rtl-ssa/changes.h

## Purpose
- Declares the lightweight descriptor object used to represent a proposed change to one instruction before the change is committed.

## Important APIs/Data Structures
- `insn_change`: holds the target `insn_info`, old access/cost views, the proposed `new_defs`, `new_uses`, `move_range`, replacement cost, and a deletion flag.
- Constructors support both ordinary rewrites and explicit deletions through `delete_action`.
- Convenience accessors expose the underlying RTL instruction, basic block, EBB, UID, old defs/uses, and old cost without requiring callers to reach into `insn_info`.
- `pp_insn_change`, `dump`, and `debug` provide the inspection interface.

## Control Flow
- The type is declarative rather than active.
- A pass constructs an `insn_change`, fills in new defs/uses and movement range, optionally turns it into a deletion, and then passes it into recognition, verification, and commit routines in other files.
- The object deliberately records “what might happen” rather than mutating any RTL or SSA state itself.

## Dependencies
- Depends on `insn_info`, `bb_info`, `ebb_info`, `def_array`, `use_array`, and `insn_range_info`.
- Its semantics rely on the cost model and access ordering defined in `insns.*` and `accesses.h`.

## Integration Points
- It is the common currency passed between optimization code, `change-utils.h`, and `changes.cc`.
- `functions.h` exposes `verify_insn_changes`, `change_insns`, and `change_insn` as the main consumers of this type.

## Risks
- The public fields (`new_defs`, `new_uses`, `move_range`, `new_cost`) make the type easy to assemble but also easy to leave partially initialized.
- Correctness depends on callers respecting the implied contract that the new access arrays and move range correspond to the current replacement RTL pattern.
- `insn_uid()` returns an unsigned view of the wrapped instruction UID even though artificial instruction UIDs are negative elsewhere; consumers need to know which instructions are valid mutation targets.

## Test/Build Signals
- The explicit print/dump surface suggests this object is expected to appear in debug traces during failed or rejected transformations.
- Because it is a narrow data container, most behavioral validation comes from downstream verification and change-application code.
