# Research: sources/gcc/gcc/gengenrtl.cc

## Purpose
`gengenrtl.cc` generates `genrtl.h`, a header of inline constructors and convenience macros for allocating and initializing RTL objects based on the definitions in `rtl.def`.

## Important APIs/Data Structures
- `struct rtx_definition { enumname, name, format; }`: local projection of `rtl.def`.
- `defs[]`: populated from `rtl.def` via `DEF_RTL_EXPR`.
- `formats[]`: collects unique RTL format strings that need constructor helpers.
- Format/constructor helpers:
  - `type_from_format`
  - `accessor_from_format`
  - `special_format`
  - `always_void_p`
  - `special_rtx`
  - `excluded_rtx`
  - `find_formats`
  - `gendef`
  - `genmacro`
  - `genheader`

## Control Flow
`main` is argument-free. It first calls `find_formats`, which scans all RTL definitions and records unique format strings that are not marked special (`*`, `V`, `S`, `n`, `r`). It then prints a generated-file legend and emits the header. `genheader` iterates each collected format and asks `gendef` to emit inline `init_rtx_fmt_<fmt>`, `gen_rtx_fmt_<fmt>`, and `alloca_rtx_fmt_<fmt>` helpers. It then walks all RTL codes and emits one `gen_rtx_<CODE>` or `gen_rtx_raw_<CODE>` macro per supported code, unless the code is on the exclusion list. The macro forwards to the appropriate format-specific constructor with either a user-provided mode or `VOIDmode` for always-void codes such as `SET`.

## Dependencies
- `bconfig.h`, `system.h`.
- Source of truth: `rtl.def`.
- Assumes runtime helpers/macros like `PUT_CODE`, `PUT_MODE`, field accessors (`XINT`, `XEXP`, etc.), `rtx_alloc`, `rtx_alloca`, and `MEM_STAT_INFO` exist in including translation units.

## Integration Points
- Generated `genrtl.h` is foundational infrastructure for RTL construction throughout GCC.
- `special_rtx` and `excluded_rtx` are required to stay in sync with `emit-rtl.cc:rtx_expander::get_rtx`, as the comments note.
- The emitted helpers bridge compact format strings in `rtl.def` to typed C++ constructor interfaces.

## Risks
- Synchronization risk is explicit: if `emit-rtl.cc` changes which codes have wrappers or special interfaces, the lists here must be updated manually.
- Format decoding is table-driven and aborts with `gcc_unreachable` on unknown letters, so new `rtl.def` format codes require source changes here first.
- The generator intentionally ignores some formats entirely; adding support for currently special formats is nontrivial.

## Test/Build Signals
- There is no MD input; success is simply generating a compilable `genrtl.h` and flushing stdout.
- Runtime/compile validation comes from broad GCC code that includes and uses the generated constructors.
- Mismatches with `rtl.def` or `emit-rtl.cc` typically surface as compile errors or assertion failures.
