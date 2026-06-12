# Research: sources/gcc/libgcc/config/nds32/isr-library/restore_usr_regs.inc

## Purpose
Defines `RESTORE_USR_REGS`, a macro that restores optional user special registers saved across interrupt handling. It only emits code for ISA extensions that expose these user registers.

## Important APIs/Data Structures
- `RESTORE_USR_REGS`: exported macro.
- `lmw.bim`: pops one packed stack slice containing the saved user special-register values.
- `mtusr`: writes values back to user special registers such as `IFC_LP`, `LB`, `LE`, and `LC`.
- Feature-selection macros: `__NDS32_EXT_IFC__`, `__NDS32_EXT_ZOL__`, `__NDS32_EXT_DSP__`.

## Control Flow
The macro is entirely preprocessor-driven. If both IFC and ZOL/DSP support are enabled, it reloads four saved words and restores `IFC_LP`, `LB`, `LE`, and `LC`. If only IFC is enabled, it reloads two words and restores just `IFC_LP`. If only ZOL or DSP is enabled, it reloads four words and restores the loop-bound registers; otherwise the macro expands to nothing.

## Dependencies
- Stack layout produced by `SAVE_USR_REGS`.
- User register definitions for `IFC_LP`, `LB`, `LE`, `LC`.
- NDS32 load-multiple and user-register write instructions.

## Integration Points
This macro is consumed by the higher-level restore helpers such as `RESTORE_PARTIAL` and, elsewhere in the ISR library, the full restore path. Its emitted sequence must stay aligned with whatever user-register payload the save-side macro stored.

## Risks
Because the emitted code depends entirely on compile-time extension flags, inconsistent configuration between compilation units can create save/restore mismatches. The branches that restore fewer logical registers still assume specific stack padding decisions made by the save-side macro, so stack-frame drift is the main correctness risk.

## Test/Build Signals
The useful signals are assembly success for each extension combination and integration tests that exercise interrupt entry/exit on CPUs with and without IFC/ZOL/DSP support. The file itself contains no assertions or symbol-level tests.
