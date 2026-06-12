# Research: sources/gcc/libgcc/config/rs6000/eabi-cn.S

## Purpose
Supplies labeled end markers for EABI special sections and the epilogues of `__init`/`__fini`.

## Important APIs/data structures
- Defines `__GOT_END__`, `__GOT1_END__`, `__GOT2_END__`, `__FIXUP_END__`, `__CTOR_END__`, `__DTOR_END__`, `__SDATA_END__`, `__SBSS_END__`, `__SDATA2_END__`, `__SBSS2_END__`, `__EXCEPT_END__`, and `__EH_FRAME_END__`.

## Control flow
- Ends `__init` and `__fini` by restoring LR and stack pointer and returning.
- Otherwise the file contributes linker-visible boundary labels only.

## Dependencies
- Used only for non-64-bit EABI builds.

## Integration points
- Linked last so startup code and relocators can measure special section ranges.

## Risks
- Like `eabi-ci.S`, this is primarily a linker contract file; symbol or section drift would break startup/runtime relocation.

## Test/build signals
- Successful constructor/destructor processing and relocation at startup are the main end-to-end signals.

