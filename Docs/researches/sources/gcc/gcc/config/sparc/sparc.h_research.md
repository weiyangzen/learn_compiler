# Research: sources/gcc/gcc/config/sparc/sparc.h

## Purpose
This is the primary SPARC GCC target description header. It defines the backend's architectural split between 32-bit and 64-bit code generation, CPU and code-model defaults, register file layout, ABI-facing stack and argument rules, assembler/linker specs, and many target macros that route generic GCC expansion and reload logic into SPARC-specific behavior.

## Important APIs/Data Structures
- `TARGET_CPU_CPP_BUILTINS()` expands to `sparc_target_macros ()`, making this header the entry point for SPARC preprocessor target defines.
- `TARGET_ARCH32`, `TARGET_ARCH64`, `TARGET_CM_MEDLOW`, `TARGET_CM_MEDMID`, `TARGET_CM_MEDANY`, and `TARGET_CM_EMBMEDANY` encode the architecture-width and code-model policy used by later macros.
- `struct sparc_args` is the core call-lowering state object. Its `words`, `prototype_p`, and `libcall_p` fields drive cumulative argument scanning through `INIT_CUMULATIVE_ARGS`.
- The register model is declared through `FIRST_PSEUDO_REGISTER`, named SPARC register ranges such as `SPARC_FIRST_INT_REG`, `SPARC_FIRST_FP_REG`, and `SPARC_FIRST_V9_FCC_REG`, plus `enum reg_class` and `sparc_regno_reg_class`.
- Frame and unwind APIs are largely macro-based: `INITIAL_ELIMINATION_OFFSET`, `RETURN_ADDR_RTX`, `INCOMING_RETURN_ADDR_RTX`, `EPILOGUE_USES`, `ASM_PREFERRED_EH_DATA_FORMAT`, and `ASM_OUTPUT_DWARF_PCREL`.
- Assembler-driver integration is centralized in `CPP_SPEC`, `ASM_SPEC`, `EXTRA_SPECS`, `LINK_GCC_C_SEQUENCE_SPEC`, and the CPU/arch sub-spec macros.

## Control Flow
Compilation starts with compile-time target selection. `TARGET_ARCH32`/`TARGET_ARCH64` resolve either from library-build defines, from `SPARC_BI_ARCH` runtime options, or from `TARGET_DEFAULT`. Those choices feed the CPP and assembler spec strings, the pointer and word-size macros, and the code model selectors.

The next layer is ABI shaping. Macros such as `POINTER_SIZE`, `Pmode`, `PARM_BOUNDARY`, `STACK_BOUNDARY`, `FIRST_PARM_OFFSET`, and `REG_PARM_STACK_SPACE` define how generic GCC call expansion sees the SPARC ABI. Argument passing uses `struct sparc_args` and `FUNCTION_ARG_REGNO_P`, while stack/frame elimination uses `ELIMINABLE_REGS` and `INITIAL_ELIMINATION_OFFSET`.

During RTL generation and final emission, the header steers unwind and prologue/epilogue behavior through return-address macros, exception-handling pointer encodings, trampoline sizes, and assembler output helpers such as `ASM_DECLARE_RESULT`, `ASM_DECLARE_REGISTER_GLOBAL`, address-vector emitters, and BSS/common directives.

## Dependencies
- Directly includes `config/vxworks-dummy.h`.
- Assumes many GCC core services and target helpers exist, including `sparc_target_macros`, `init_cumulative_args`, `sparc_type_code`, `sparc_profile_hook`, `constant_address_p`, `legitimate_pic_operand_p`, `sparc_regmode_natural_size`, `sparc_leaf_reg_remap`, and various RTL constructors.
- Uses GCC-wide globals and concepts such as `cfun`, `crtl`, `flag_pic`, `TARGET_INITIALIZER`, machine modes, DWARF encodings, and assembler-output helpers.

## Integration Points
- Other SPARC subtarget headers are expected to include this file and override selected macros; the file explicitly documents that pattern.
- OS fragments such as `sysv4.h`, `tso.h`, and `vxworks.h` hook into the defaults here by overriding specs, memory-model defaults, stack rules, or long-double sizing.
- Frontend-visible behavior is exposed through predefined macros, C type sizes, `wchar_t` sizing, and exception/unwind encoding policies.
- The assembler and linker are integrated through spec strings and CPU/arch option translation such as `-Av9`, `-xarch=sparc4`, and PIC-specific `%{...:-K PIC}` fragments.

## Risks
- This file is macro-dense and policy-heavy; small changes can silently alter ABI, register allocation, unwind tables, or driver command lines across many SPARC variants.
- The dual 32/64-bit and bi-arch logic is easy to misconfigure because defaults depend on `TARGET_CPU_DEFAULT`, `TARGET_DEFAULT`, and optional `SPARC_BI_ARCH`.
- Several comments call out approximations or hacks, including stack-bias handling and return-address offsets, which means changes around frame layout require extra care.
- Many hooks assume external helper implementations are consistent with these macros; drift between declarations here and logic in `.cc` files would be hard to diagnose.

## Test/Build Signals
- Successful builds should show correct CPP and assembler option selection for `-m32`/`-m64`, CPU defaults, and PIC combinations.
- ABI-sensitive tests would exercise argument passing, frame elimination, nested functions, EH unwinding, global register variables, and address-vector emission.
- Debug/unwind validation should confirm the DWARF return column, PC-relative EH encodings, and trampoline sizing across both 32-bit and 64-bit SPARC targets.
