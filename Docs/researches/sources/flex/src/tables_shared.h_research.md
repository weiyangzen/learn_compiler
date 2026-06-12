# Research: sources/flex/src/tables_shared.h

## Purpose
This header defines the binary table format shared between the flex generator and scanners that consume serialized tables. It declares table IDs, payload flags, header/data structures, and utility macros used by both sides.

## Important APIs/Data Structures
- Format constants:
  - `YYTBL_MAGIC`
  - `YYTDFLAGS2BYTES(...)`
- Enums:
  - `enum yytbl_id`
  - `enum yytbl_flags`
- Structures:
  - `struct yytbl_hdr`
  - `struct yytbl_data`
- Shared helper declaration:
  - `yytbl_calc_total_len(const struct yytbl_data *tbl)`
- Dual-use visibility macro:
  - `yyskel_static`

## Control Flow
1. Generator code populates `yytbl_hdr` and `yytbl_data` instances according to these declarations.
2. Serialization code writes those structures’ logical contents to disk in a format described by the enums and flags.
3. Generated scanner support can include the same declarations to interpret table payload widths and sizes consistently.

## Dependencies
- In generator builds it is included through `tables.h`.
- In scanner/skeleton contexts it is wrapped by `FLEX_SCANNER` and `m4_ifdef` logic so the same file can participate in generated code.

## Integration Points
- Forms the formal contract between `tables.c` and any reader or verifier of external table files.
- The enum IDs correspond directly to scanner runtime table families such as `accept`, `base`, `chk`, `def`, `nxt`, and transition structs.

## Risks
- This is effectively an ABI/specification header; incompatible edits would break serialized table compatibility.
- The mixed C/preprocessor/m4 style makes the file harder to reason about than a normal header.
- `YYTD_PTRANS` and `YYTD_STRUCT` semantics depend on external documentation and scanner-side code staying in sync.

## Test/Build Signals
- External-table compatibility tests are the strongest runtime signal.
- Cross-version or cross-platform tests are especially relevant because this file defines padding, widths, and magic values that must remain stable.
