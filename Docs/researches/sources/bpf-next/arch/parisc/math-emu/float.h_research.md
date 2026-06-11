# Research: sources/bpf-next/arch/parisc/math-emu/float.h

Source group: `group-000807-c28a99ab2159`
Grouped report: `Docs/researches/groups/group-000807-c28a99ab2159_research.md`

## `sources/bpf-next/arch/parisc/math-emu/float.h`
- Purpose: central PA-RISC math-emulation ABI/header; defines raw layouts for single/double/quad floats, temporary extended formats, fixed-point helper structs, FP status/exception register bitfields, rounding/exception constants, and opcode/class IDs used by the emulation routines.
- Key symbols/deps: includes [fpbits.h], [hppa.h], and `fpu.h` via `#define LOCORE`; exposes dense macros like `S*`/`D*` accessors, `Deposit_*`, `Is_*`, `Rounding_mode()`, trap/flag setters, `quad_floating_point`, `dblwd`, `quadwd`, and precision constants such as `SGL_P`, `DBL_BIAS`, `QUAD_EMAX`.
- Integration/risks/study notes: this header is the contract layer every arithmetic file builds on, and it assumes a `status` pointer is in scope for `Fpustatus_register`; heavy macro use, global names (`FALSE`, `NULL`, `VOID`), and legacy type aliases make side effects and namespace collisions easy, so reading callers with macro expansion in mind is important.
