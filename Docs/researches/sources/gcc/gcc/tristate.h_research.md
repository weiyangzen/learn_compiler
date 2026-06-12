# Research: sources/gcc/gcc/tristate.h

## Purpose
This header declares GCC's `tristate` abstraction, a tiny utility for representing true, false, or unknown in analysis code that cannot always prove a boolean fact.

## Important APIs/Data Structures
The main data structure is class `tristate`, containing enum `value` with `TS_UNKNOWN`, `TS_TRUE`, and `TS_FALSE`, plus the private field `m_value`. Public APIs include constructors from `enum value` and `bool`, `unknown()`, `as_string()`, predicates like `is_known()` and `is_true()`, logical methods `not_`, `or_`, `and_`, equality operators, and `get_value()`. The header also overloads `!`, `||`, and `&&` to forward into those methods.

## Control Flow
Most logic in the header is inline and trivial: constructors normalize `bool` into the enum, query helpers compare `m_value`, and operators delegate to the out-of-line methods in `tristate.cc`. Runtime branching of the actual truth tables lives in the implementation file.

## Dependencies
The header is intentionally light and self-contained. It does not include GCC-heavy headers, which makes it easy to use from analyses and utility code without pulling in broad compiler state.

## Integration Points
Any GCC pass or helper that wants three-valued logic includes this header. Because the operators are overloaded, client code can write natural boolean-like expressions while still preserving unknown values.

## Risks
The API looks bool-like but is not short-circuiting in the C++ language sense; `operator||` and `operator&&` are normal function calls on already-evaluated operands. Code that assumes lazy evaluation would be wrong. The interface also assumes all users understand that `unknown` is a first-class state, not an error.

## Test/Build Signals
Behavioral coverage is supplied by the selftests in `tristate.cc`. For this header itself, the main build signal is successful inclusion across different GCC subsystems without creating unnecessary dependency coupling.
