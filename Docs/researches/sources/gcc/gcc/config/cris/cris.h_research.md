# Research: sources/gcc/gcc/config/cris/cris.h

## Purpose
This header is the CRIS target configuration contract for GCC. It defines driver specs, target defaults, register layout, ABI rules, addressing constraints, stack/frame conventions, assembler output macros, debugger mappings, and many machine-specific preprocessor hooks that the rest of the CRIS backend and GCC core consume.

## Important APIs/data structures
- Driver/spec macros:
  `CPP_SPEC`, `CC1_SPEC`, `ASM_SPEC`, `LINK_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `EXTRA_SPECS`.
- CPU/version controls:
  `cris_cpu_version`, `CRIS_CPU_BASE`, `CRIS_CPU_ETRAX4`, `CRIS_CPU_SVINTO`, `CRIS_CPU_NG`, `TARGET_HAS_MUL_INSNS`, `TARGET_HAS_LZ`, `TARGET_HAS_BREAK`, `TARGET_HAS_SWAP`.
- Register/ABI constants:
  `CRIS_LAST_GENERAL_REGISTER`, `CRIS_FIRST_ARG_REG`, `CRIS_MAX_ARGS_IN_REGS`, `CRIS_STRUCT_VALUE_REGNUM`, `STACK_POINTER_REGNUM`, `HARD_FRAME_POINTER_REGNUM`, `FRAME_POINTER_REGNUM`, `ARG_POINTER_REGNUM`, `STATIC_CHAIN_REGNUM`.
- Register classification:
  `enum reg_class`, `REG_CLASS_NAMES`, `REG_CLASS_CONTENTS`, `REGNO_REG_CLASS`, `BASE_REG_CLASS`, `INDEX_REG_CLASS`, `REG_ALLOC_ORDER`.
- Calling convention data structure:
  `struct cum_args { int regs; };` exposed through `CUMULATIVE_ARGS`.
- Frame/elimination hooks:
  `RETURN_ADDR_RTX`, `EH_RETURN_DATA_REGNO`, `EH_RETURN_STACKADJ_RTX`, `ELIMINABLE_REGS`, `INITIAL_ELIMINATION_OFFSET`.
- Addressing/output hooks:
  `CONSTANT_ADDRESS_P`, `LEGITIMIZE_RELOAD_ADDRESS`, `SELECT_CC_MODE`, `TARGET_ASM_OUTPUT_IDENT`, `ASM_OUTPUT_SYMBOL_REF`, `ASM_OUTPUT_LABEL_REF`, `ASM_OUTPUT_CASE_END`.

## Control flow
- The header is organized as a porting manual style declaration file rather than executable code, but it still defines critical compile-time control flow:
  driver options are rewritten by `CPP_SPEC`, `CC1_SPEC`, `ASM_SPEC`, and subtarget-specific `EXTRA_SPECS`;
  ABI and register decisions are selected by macros such as `FUNCTION_ARG_REGNO_P`, `EH_RETURN_DATA_REGNO`, and `REGNO_OK_FOR_BASE_P`;
  code generation behavior is routed into `cris.cc` via hooks/macros such as `RETURN_ADDR_RTX`, `INITIAL_ELIMINATION_OFFSET`, `LEGITIMIZE_RELOAD_ADDRESS`, `SELECT_CC_MODE`, and `TARGET_ASM_OUTPUT_IDENT`.
- CPU defaults flow from `TARGET_CPU_DEFAULT` and `TARGET_DEFAULT`, then become runtime feature tests via `cris_cpu_version`-based predicates like `TARGET_HAS_SWAP`.
- Stack/frame behavior flows from layout macros:
  `STACK_BOUNDARY`, `DATA_ALIGNMENT`, `ACCUMULATE_OUTGOING_ARGS`, elimination tables, and DWARF register mappings.
- Calling convention flow is encoded by the `cum_args.regs` counter, argument-register predicates, aggregate-return register choice, and register save/use conventions.
- Assembler emission flow is strongly customized through symbol/label output macros, common/local declaration emission, push/pop helpers, case table emission, and alignment directives.

## Dependencies
- Depends on GCC core target-macro infrastructure and generated backend headers that interpret these macros.
- Relies on `cris.cc` implementations for many macro targets, including return address handling, elimination offsets, reload address legalization, CC-mode selection, and assembly callbacks.
- Assumes CRIS machine-description register numbers such as `CRIS_SRP_REGNUM`, `CRIS_MOF_REGNUM`, `CRIS_CC0_REGNUM`, `CRIS_SP_REGNUM`, and `CRIS_REAL_FP_REGNUM` are defined elsewhere in the backend.
- References other generic or subtarget headers conceptually, including `elfos.h`, `linux.h`, and `config/cris/linux.h`, which this file explicitly overrides in several places.

## Integration points
- Integrates with the GCC driver through spec strings that translate frontend options into preprocessor, cc1, assembler, and linker arguments.
- Integrates with register allocation and reload through register class contents, allocation order, base/index predicates, and secondary reload decisions.
- Integrates with stack unwinding/debug info through DWARF frame register mappings, return-column definitions, and elimination rules.
- Integrates with libgcc and runtime conventions through `TARGET_EDOM`, trampolines, case-vector settings, and ABI register assignments.
- Integrates with assembler and linker behavior for the CRIS ELF subtarget via `CRIS_*_SUBTARGET_SPEC` and related overrides of generic ELF/Linux defaults.

## Risks
- This file encodes many ABI and backend invariants as macros; inconsistencies with `cris.cc` or `.md` files will surface as subtle miscompilations rather than obvious type errors.
- Option spec strings are complex and include deprecated aliases (`-metrax4`, `-metrax100`) plus multiple fallback paths. Maintenance mistakes here can silently change frontend-driver behavior.
- Register-class and elimination macros depend on exact register numbering and on `reg_renumber` behavior after allocation; breakage here would affect reload, LRA, and address legitimacy.
- The file intentionally overrides defaults from generic headers. Future upstream changes in generic ELF/Linux behavior could make these overrides stale or incompatible.
- Alignment and data layout macros include historical compatibility caveats; changing them can affect ABI, structure layout, atomic support, and runtime library expectations.

## Test/build signals
- The header contains compile-time checks such as the `#error` for unexpected `TARGET_CPU_DEFAULT` stringization assumptions, which provides an immediate build signal if the default CPU macro shape changes.
- Numerous comments refer to empirical tuning and historical regressions, implying that CRIS backend validation relies on code-size/performance-sensitive test cases in addition to correctness tests.
- The file’s hook macros require corresponding functions in `cris.cc`; link or compile failures in the backend are immediate signals that the declarative interface has drifted.
- Changes to specs, register sets, or layout macros would need target tests that cover argument passing, unwind info, case tables, assembler emission, and atomic alignment, because those areas are explicitly customized here.
