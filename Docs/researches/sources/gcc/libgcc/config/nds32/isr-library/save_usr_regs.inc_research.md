# Research: sources/gcc/libgcc/config/nds32/isr-library/save_usr_regs.inc

## Purpose
Defines `SAVE_USR_REGS`, which saves optional NDS32 user special registers associated with IFC and zero-overhead-loop/DSP extensions into the interrupt stack frame.

## Important APIs/Data Structures
- `SAVE_USR_REGS`: exported macro.
- `mfusr`: reads `IFC_LP`, `LB`, `LE`, and `LC` when available.
- `smw.adm`: pushes the gathered values, sometimes including an extra scratch register solely to preserve 8-byte stack alignment.
- Feature macros: `__NDS32_EXT_IFC__`, `__NDS32_EXT_ZOL__`, `__NDS32_EXT_DSP__`.

## Control Flow
The macro chooses among three preprocessor branches. With both IFC and ZOL/DSP support enabled, it reads four real user registers and stores all four. With IFC only, it reads `IFC_LP` and stores it along with the current `r2` value as padding. With ZOL/DSP only, it reads `LB`, `LE`, and `LC` and stores them along with the current `r4` value as padding. If none of those extensions are enabled, the macro emits nothing.

## Dependencies
- NDS32 user-register read instruction support.
- A matching restore macro that understands which slots are real values and which are alignment padding.
- Stack alignment conventions requiring 8-byte granularity.

## Integration Points
This helper is invoked from the full and partial save macros before MAC and FPU state is appended. Its padding behavior is part of the binary stack-frame ABI for ISR save/restore within this library.

## Risks
The use of live general-register values as alignment padding means restore code must ignore or overwrite those slots exactly as designed. Any future extension to the saved user-register set must preserve the alignment contract and remain synchronized with `RESTORE_USR_REGS`.

## Test/Build Signals
Build coverage should include all extension combinations so each preprocessor branch assembles. Runtime interrupt tests on IFC- and DSP-capable targets are needed to confirm the saved loop/control registers survive ISR execution and that stack alignment remains valid for following save blocks.
