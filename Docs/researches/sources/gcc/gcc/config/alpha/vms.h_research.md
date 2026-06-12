# Research: sources/gcc/gcc/config/alpha/vms.h

## Purpose
This is the major Alpha/VMS target overlay. It repurposes the generic Alpha backend for VMS object and ABI conventions, including register policy, argument classification, section naming, debug defaults, EH layout, pointer semantics, and VMS-specific linker/startup rules.

## Important APIs/Data Structures
- Enables `OBJECT_FORMAT_ELF` pragmatically while disabling `USE_TM_CLONE_REGISTRY`, reflecting a partial ELF compatibility layer for VMS.
- Replaces core register macros such as `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `REG_ALLOC_ORDER`, `HARD_FRAME_POINTER_REGNUM`, and `EPILOGUE_USES`.
- Defines `enum avms_arg_type` and `avms_arg_info`, then overrides `CUMULATIVE_ARGS` and `INIT_CUMULATIVE_ARGS` to track per-argument VMS type classes.
- Redirects hooks to VMS helpers like `alpha_vms_initial_elimination_offset`, `vms_output_aligned_decl_common`, `vms_asm_out_constructor`, `vms_asm_out_destructor`, `vms_asm_named_section`, and `vms_valid_pointer_mode`.
- `SUBTARGET_OVERRIDE_OPTIONS` forces terse VMS debug info by default and disables jump tables under PIC.

## Control Flow
- Preprocessing adds `__ALPHA` and selects `__G_FLOAT` or `__IEEE_FLOAT` based on `TARGET_FLOAT_VAX`.
- During option override, the target injects default VMS debugging when the user did not request debug info explicitly, then turns off jump tables for PIC to avoid unsafe absolute-address tables.
- Backend code generation consults the VMS-specific cumulative-argument structure and altered frame-pointer/register model throughout call expansion and frame elimination.
- Assembly and linking phases use VMS section names, constructor/destructor hooks, altered case-vector emission, and specialized `LINK_SPEC`, `STARTFILE_SPEC`, and `ENDFILE_SPEC`.

## Dependencies
- Builds on `alpha.h` but intentionally overrides many of its assumptions.
- Depends on VMS-specific helper functions and option variables such as `flag_vms_malloc64`, `flag_vms_pointer_size`, `write_symbols`, `debug_info_level`, and `flag_pic`.
- Uses GCC EH, debug, and RTL APIs, but with VMS-tailored handlers and section semantics.

## Integration Points
- This file is the bridge between the generic Alpha backend and the VMS runtime/linker/debug ecosystems.
- The VMS-specific pointer validation, constructor/destructor emission, and debug defaulting affect both front-end-visible ABI behavior and backend machine code structure.
- Comments explicitly document why PIC disables jump tables, making this file part of the port’s security and correctness story.

## Risks
- The overlay is dense and cross-cutting; small edits can affect calling convention, unwinding, debug output, and startup behavior simultaneously.
- The pseudo-ELF compromise is fragile: enough ELF machinery is enabled to build crt support, but several ELF assumptions are explicitly invalid on VMS.
- The PIC jump-table workaround avoids a security hole but can affect performance and switch lowering behavior in non-obvious ways.

## Test/Build Signals
- Target validation needs VMS-specific compile/link tests for startup files, shared vs non-shared paths, debug defaults, constructor/destructor emission, and PIC switch lowering.
- The comments around `make`-time helper objects like `vms-dwarf2eh.o` and `vms-dwarf2.o` indicate important linker integration artifacts that should exist in successful builds.
