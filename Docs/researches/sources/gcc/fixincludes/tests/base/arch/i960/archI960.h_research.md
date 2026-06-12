# Research: sources/gcc/fixincludes/tests/base/arch/i960/archI960.h

## Purpose
This fixture captures the expected output of the `va_i960_macro` fix. It verifies that macros and externs used by `va-i960.h` are renamed from reserved double-underscore forms to `__vx...` names in the VxWorks i960 header.

## Important APIs/Data Structures
- Guard macro under test: `VA_I960_MACRO_CHECK`.
- Renamed identifiers:
  `__vsiz -> __vxvsiz`
  `__vali -> __vxvali`
  `__vpad -> __vxvpad`
  `__alignof__ -> __vxalignof__`

## Control Flow
1. When the check macro is defined, the transformed externs and macro are emitted.
2. The file contains no additional branching; it simply records the expected renamed forms.

## Dependencies
- Derived from `inclhack.def` rule `va_i960_macro`.
- Tied to VxWorks i960 varargs support conventions.

## Integration Points
- Used by regression tests to ensure reserved implementation-namespace collisions are rewritten consistently.
- Connects to the broader VxWorks/header-namespace cleanup policy in `inclhack.def`.

## Risks
- Namespace rewrites are compatibility-sensitive: the transformed names must match whatever GCC-side consumers expect.
- The fixture does not show whether all references within the original header were consistently updated, only the expected transformed snippet.

## Test/Build Signals
- `VA_I960_MACRO_CHECK` is the test trigger.
- The `__vx...` names are the primary expected-output signal.
- Generated preamble indicates this is `fixincludes` output.
