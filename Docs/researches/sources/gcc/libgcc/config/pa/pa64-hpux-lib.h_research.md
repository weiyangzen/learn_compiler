# Research: sources/gcc/libgcc/config/pa/pa64-hpux-lib.h

## Purpose
This header customizes libgcc/crt startup behavior for 64-bit HP-UX on PA-RISC. Its main job is to make constructor and destructor registration work with both HP and GNU linkers using `.init/.fini` and `.init_array/.fini_array`, avoiding `collect2`.

## Important APIs/Data Structures
- `PA_INIT_FRAME_DUMMY_ASM_OP`: optionally emits `frame_dummy` into init arrays when EH frame registration is needed.
- `PA_CRTBEGIN_HACK`: inline-assembly block that defines `__do_global_ctors_aux` and emits array entries for constructor/destructor sequencing.
- `DTOR_LIST_BEGIN`: target-specific replacement for crtstuff’s destructor list start, augmented with the HP-UX array hack.
- `func_ptr`, `__CTOR_LIST__`, and `__DTOR_LIST__` are expected to come from crtstuff/libgcc context.

## Control Flow
- `__do_global_ctors_aux` walks `__CTOR_LIST__` to the end sentinel and then invokes constructors in reverse list order.
- The macro then emits linker-visible entries into HP and GNU init/fini array sections so both linkers can arrange startup/shutdown calls.
- `DTOR_LIST_BEGIN` picks either an assembler-section form or an explicit `section(".dtors")` form, then appends `PA_CRTBEGIN_HACK`.

## Dependencies
- Depends on crtstuff/libgcc macros such as `TEXT_SECTION_ASM_OP`, `HP_INIT_ARRAY_SECTION_ASM_OP`, `GNU_INIT_ARRAY_SECTION_ASM_OP`, `STATIC`, and `func_ptr`.
- Relies on HP-UX and GNU linker behavior for init/fini arrays.
- Conditional on `__LIBGCC_EH_FRAME_SECTION_NAME__` and `__LIBGCC_DTORS_SECTION_ASM_OP__`.

## Integration Points
- Included by PA64 HP-UX libgcc/crt build machinery, not by normal application code.
- Interacts directly with `crtbegin`/`crtstuff.c` startup and teardown logic.
- Ensures EH frame registration and C++ global ctor/dtor ordering remain compatible across toolchains.

## Risks
- Constructor/destructor ordering is linker-sensitive; changing emission order can break static initialization semantics.
- Inline assembly hardcodes section directives and PA plabel syntax, so portability is intentionally narrow.
- Assumes the HP linker’s reversed init-array semantics described in comments; if those assumptions drift, startup ordering breaks.

## Test/Build Signals
- This is build-time configuration glue, so validation comes from successful crt/libgcc builds and runtime ctor/dtor order tests on HP-UX PA64.
- The comments explicitly document why `collect2` is avoided and what linker behaviors are being worked around, which is the key maintenance signal.
