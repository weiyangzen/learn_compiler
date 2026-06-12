# Research: sources/gcc/gcc/config/alpha/elf.h

## Purpose
This header overlays the generic Alpha target with ELF-specific assembler, BSS, aliasing, unwind, and CRT behaviors. It is the common Alpha-on-ELF base used by Linux and NetBSD style targets.

## Important APIs/Data Structures
- Spec overrides `CC1_SPEC` and `ASM_SPEC` control how `gcc` passes `-G`, `-relax`, and `-mcpu` options downstream.
- Assembly emission macros such as `ASM_OUTPUT_ALIGN`, `ASM_OUTPUT_ALIGNED_LOCAL`, `ASM_OUTPUT_ALIGNED_BSS`, `ASM_OUTPUT_DEF`, and `ASM_OUTPUT_DEF_FROM_DECLS` redefine ELF object generation details.
- `ASM_PREFERRED_EH_DATA_FORMAT` selects 32-bit PC-relative EH encodings with indirect mode for global data.
- `CRT_CALL_STATIC_FUNCTION` emits GP-establishing startup stubs for `_init` and `_fini`.

## Control Flow
- During assembly emission, GCC switches section selection and alignment policy through `ASM_OUTPUT_ALIGNED_LOCAL/BSS`, choosing `.sbss` or `.bss` based on size relative to `g_switch_value`.
- Alias output for functions emits both the visible alias and a `$alias..ng = $name..ng` helper mapping to preserve Alpha-specific symbol conventions.
- EH and CRT setup are chosen by macros at code-generation time rather than runtime branching.

## Dependencies
- Depends on base Alpha hooks from `alpha.h`, generic ELF section helpers, and GCC globals like `flag_inhibit_size_directive`.
- Uses linker capability macros such as `HAVE_LD_EH_FRAME_HDR`.

## Integration Points
- Intended to be included by ELF subtargets like `linux-elf.h` and `netbsd.h`.
- Its EH data-format choice must match runtime unwinder expectations and Alpha GP-relative relocation constraints.
- Startup stubs integrate with crtstuff and linker-managed `_init`/`_fini` sequencing.

## Risks
- The BSS/small-data split depends on `-G` sizing; mistakes affect section placement and potentially relocation validity.
- Alias emission is architecture-specific and easy to break if GCC’s function-symbol model changes.
- The chosen EH encoding assumes Alpha application layout constraints and ELF runtime behavior; changing them can break unwinding on shared objects.

## Test/Build Signals
- Validation comes from successful assembly and link of Alpha ELF targets, especially small-data objects, aliases, unwind tables, and constructor/finalizer paths.
- The conditional `LINK_EH_SPEC` is a clear build signal that linker feature detection affects emitted specs.
