# Research: sources/gcc/gcc/config/riscv/gen-riscv-mcpu-texi.cc

## Purpose
Generates the Texinfo list of valid `-mcpu=` processor strings from the RISC-V core definition table.

## Important APIs/data structures
- `main()`.
- `std::vector<std::string> coreNames`.
- `RISCV_CORE(CORE_NAME, ARCH, MICRO_ARCH)` inclusion over `riscv-cores.def`.

## Control flow
The program prints a fixed manual preamble, collects every `CORE_NAME` from `riscv-cores.def`, and renders them as a comma-separated Texinfo list with a period after the final item.

## Dependencies
Depends entirely on the contents and macro shape of `riscv-cores.def`.

## Integration points
Build-time documentation generator for the GCC manual. It keeps the documented `-mcpu` values synchronized with the backend core table.

## Risks
Very low algorithmic complexity, but formatting is manual and brittle. Duplicate or malformed core names in `riscv-cores.def` would flow straight into the docs.

## Test/build signals
No self-tests. Validation comes from successful doc regeneration and a correct rendered `-mcpu` option list.
