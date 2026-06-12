# Research: sources/gcc/gcc/config/csky/csky.h

## Purpose

`csky.h` is the primary target description header for GCC’s C-SKY backend. It defines the architectural constants, ABI policy macros, register file layout, register classes, stack and data layout rules, assembler syntax hooks, debug register mappings, and target-driver defaults that GCC needs before the implementation code in `csky.cc` can plug in behavior. In practice, this header is the declarative contract between generic GCC backend code and C-SKY-specific semantics.

## Important APIs and Data Structures

The file is macro-heavy rather than function-heavy. Important interface groups are:

- Register predicates and constant helpers:
  - `CSKY_GENERAL_REGNO_P`, `CSKY_VREG_LO_P`, `CSKY_VREG_HI_P`, `CSKY_HILO_REG_P`
  - constant-range predicates such as `CSKY_CONST_OK_FOR_I`, `..._J`, `..._Ud`, `..._Uk`
- Target-feature adapters:
  - `CSKY_TARGET_ARCH(arch)` compares `csky_base_arch`
  - `CSKY_ISA_FEATURE(IDENT)` indexes `csky_arch_isa_features[]`
  - policy macros such as `TARGET_SOFT_FLOAT`, `TARGET_HARD_FLOAT_ABI`, `TARGET_SUPPORT_FPV2`, `TARGET_SUPPORT_FPV3`
- ABI and machine-layout state:
  - `CUMULATIVE_ARGS` tracks integer register index, floating register index, and `stdarg` mode during argument assignment.
  - `FIXED_REGISTERS`, `CALL_REALLY_USED_REGISTERS`, `REGISTER_NAMES`, `ADDITIONAL_REGISTER_NAMES`, and `REG_ALLOC_ORDER` describe the hard register file and allocation policy.
  - `enum reg_class`, `REG_CLASS_NAMES`, and `REG_CLASS_CONTENTS` define GCC’s register-class model for the target.
- GCC integration hooks expressed as macros:
  - stack/calling convention hooks like `RETURN_ADDR_RTX`, `INITIAL_ELIMINATION_OFFSET`, `INIT_CUMULATIVE_ARGS`, `FUNCTION_ARG_REGNO_P`
  - assembly hooks like `ASM_OUTPUT_ALIGNED_COMMON`, `ASM_OUTPUT_ADDR_DIFF_ELT`, `ASM_OUTPUT_CASE_LABEL`
  - debugging hooks like `DEBUGGER_REGNO`, `DWARF_FRAME_RETURN_COLUMN`
  - driver defaults like `MULTILIB_DEFAULTS` and `OPTION_DEFAULT_SPECS`

Externally provided state referenced here includes:

- `extern enum csky_base_architecture csky_base_arch;`
- `extern int csky_arch_isa_features[];`
- `extern enum reg_class regno_reg_class[FIRST_PSEUDO_REGISTER];`
- `extern const int csky_debugger_regno[];`

## Control Flow

Although the file contains no executable control flow of its own, it drives backend behavior in a few layered stages:

1. Preprocessor-time selection:
   `csky_opts.h` and `csky_isa.h` are included so this header can express architecture- and ISA-dependent macros in terms of generated enums and the runtime feature array.
2. GCC generic backend queries:
   generic code asks macro questions such as register availability, stack direction, argument-register eligibility, address validity, and debugging register mappings.
3. Implementation handoff:
   macros like `TARGET_CPU_CPP_BUILTINS()`, `INIT_EXPANDERS`, `LEGITIMATE_PIC_OPERAND_P`, and `RETURN_ADDR_RTX` redirect generic GCC paths into C-SKY implementation functions in `csky.cc`.
4. Assembler/debug emission:
   later RTL and final-output passes rely on the formatting macros and jump-table policies defined here.

The file therefore acts like a policy layer. Control flow in generic GCC backend code changes based on the values and hooks declared here, especially for stack frame elimination, register allocation, case vector emission, and hard-float versus soft-float calling convention behavior.

## Dependencies

`csky.h` depends on several target-local generated headers and GCC-wide macro contracts:

- `csky_opts.h` for architecture and CPU enums like `CSKY_BASE_ARCH_*` and `TARGET_CPU_*`.
- `csky_isa.h` for ISA feature enumerators and `CSKY_ISA_FEATURE_GET`.
- GCC global backend headers for macro meanings such as `Pmode`, `DWARF2_DEBUGGING_INFO`, `REG_CLASS_CONTENTS`, and assembler hook names.

Semantically, it depends on implementation functions in `csky.cc` for many hook endpoints, including:

- `csky_return_addr`
- `csky_initial_elimination_offset`
- `csky_init_cumulative_args`
- `csky_cpu_cpp_builtins`
- `csky_legitimate_pic_operand_p`
- `csky_init_expanders`

It also assumes a specific register-numbering scheme that must match `csky.cc`, `csky.md`, and debugger/unwind conventions.

## Integration Points

- The header is included by target implementation code and by generated backend files that need target macros.
- `csky.cc` consumes nearly every externally visible declaration here, especially register-number-based policies, calling convention macros, and the target hook redirections.
- `csky_isa.h` and `csky_opts.h` are pulled in here specifically so other code can use `CSKY_TARGET_ARCH` and `CSKY_ISA_FEATURE` in macros without ordering problems.
- GCC’s register allocator, reload, final emission, jump-table lowering, exception unwinding, and driver/multilib selection all read policy from this file.
- Debug tooling integrates through `DEBUGGER_REGNO`, `DWARF_FRAME_REGNUM`, and `DWARF_FRAME_RETURN_COLUMN`, which must agree with the debugger register map emitted from `csky.cc`.

## Risks

- The header encodes a large amount of ABI policy as macros; subtle mistakes can alter calling convention, frame layout, or register allocation globally without a localized failure point.
- Register numbering and class bitmasks are brittle. `FIRST_PSEUDO_REGISTER`, `REG_CLASS_CONTENTS`, `REGISTER_NAMES`, and debugger mappings must remain synchronized with implementation code and architecture docs.
- Several policies are architecture-conditional inside macros, which makes them easy to misuse in contexts where option state is not yet fully normalized.
- The C-SKY backend treats vector/FPU registers specially across ABI and DWARF flows; the register and mode macros here are a key dependency for that correctness.
- Driver defaults such as `MULTILIB_DEFAULTS` and `OPTION_DEFAULT_SPECS` are easy to overlook but can silently change the default target CPU/endianness/float ABI seen by users.

## Test/Build Signals

- This file’s correctness is signaled indirectly by successful compilation of the C-SKY backend and by the absence of macro-contract breakage in GCC generic code.
- ABI-sensitive tests should exercise small-struct returns, varargs, hard-float versus soft-float calling conventions, frame-pointer elimination, and jump-table lowering.
- Register-allocation and reload tests are relevant because `FIXED_REGISTERS`, `CALL_REALLY_USED_REGISTERS`, `REG_ALLOC_ORDER`, and `REG_CLASS_CONTENTS` live here.
- Debug and unwind tests matter because the file defines `DEBUGGER_REGNO`, DWARF frame column policy, and incoming return-address conventions.
- Driver/multilib tests are also relevant because the header hard-codes default CPU, endianness, and float ABI choices.
