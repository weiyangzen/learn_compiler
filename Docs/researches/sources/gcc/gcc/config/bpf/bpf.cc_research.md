# Research: sources/gcc/gcc/config/bpf/bpf.cc

## Purpose
This is the main implementation file for the GCC BPF target backend. It wires target hooks into `targetm`, normalizes BPF options, defines ABI and frame behavior, prints operands and addresses, expands BPF-specific builtins and memory ops, emits BTF/BTF.ext side data, and enforces architectural restrictions such as no indirect calls or constructors.

## Important APIs/Data Structures
- `struct machine_function { int local_vars_size; };` stores per-function stack-frame state.
- Target attribute handlers validate `kernel_helper`, `preserve_access_index`, and `naked`.
- `bpf_option_override` is the central option-normalization hook. It enables CO-RE/BTF coupling, disables LTO for CO-RE, derives ISA feature booleans, and disables unsupported stack protectors and sibling calls.
- Hook implementations cover function values, frame layout, register-mode validity, address legitimacy, argument passing, constructors/destructors, section naming, unwind/line info, and inline memory operations.
- `bpf_output_call`, `bpf_output_move`, `bpf_print_operand`, and `bpf_print_operand_address` are core assembly-emission helpers.
- Builtin support is split between frontend registration (`bpf_init_builtins`), generic dispatch (`bpf_expand_builtin`, `bpf_resolve_overloaded_builtin`), and CO-RE-specific delegation to `core-builtins.cc`.
- `struct gcc_target targetm = TARGET_INITIALIZER;` finalizes hook registration.

## Control Flow
- During target initialization, GCC includes this file’s hook macros and uses `TARGET_INITIALIZER` to populate `targetm`.
- `bpf_option_override` runs early to set `init_machine_status`, verify BTF/CO-RE requirements, derive feature flags from `bpf_isa`, and shut off unsupported generic optimizations.
- For each function:
  - `bpf_compute_frame_layout` rounds frame size and enforces the eBPF stack limit.
  - `bpf_function_prologue` records BTF func_info metadata.
  - `bpf_expand_prologue` and `bpf_expand_epilogue` emit almost no classic save/restore code because BPF relies on verifier-visible fresh registers; non-`naked` functions end with `gen_exit()`.
- During RTL expansion:
  - `bpf_expand_cbranch` rewrites unsupported `<`/`<=` style comparisons when jump-extension instructions are unavailable.
  - argument hooks map up to five words into `R1`-`R5` and diagnose overflow.
  - builtin expansion handles packet-load builtins directly and delegates CO-RE builtins to `bpf_expand_core_builtin`.
  - `bpf_expand_cpymem` and `bpf_expand_setmem` inline constant-size memory ops up to a threshold, otherwise forcing diagnostics and libcalls.
- During final output:
  - operand/address printers choose normal or pseudoc syntax and understand `UNSPEC_CORE_RELOC`.
  - section naming quotes unusual names to preserve BPF section semantics.
  - unwind emission is repurposed to emit BTF.ext line-info labels through `bpf_output_line_info`.
  - file finalization writes `.BTF.ext` and finalizes BTF when enabled.

## Dependencies
- Pulls in a broad slice of GCC middle-end and backend headers: RTL, reload, gimple, pass manager, builtins, diagnostics, and output support.
- Depends on `core-builtins.h` for CO-RE builtins and on `btfext-out.h` transitively through those builtins.
- Uses generated option state such as `bpf_isa`, `bpf_has_*`, `asm_dialect`, `TARGET_BPF_CORE`, `TARGET_XBPF`, and `bpf_inline_memops_threshold`.
- Calls numerous GCC helper APIs such as `add_builtin_function`, `maybe_expand_insn`, `emit_cmp_and_jump_insns`, `set_conv_libfunc`, `default_elf_asm_named_section`, `btf_add_func_info_for`, and `btf_ext_output`.

## Integration Points
- This file is the concrete implementation behind the macro contracts declared in `bpf.h` and `bpf-protos.h`.
- It integrates with `core-builtins.cc` for the CO-RE lowering and relocation pipeline.
- It integrates with `btfext-out.cc` for `.BTF.ext` generation and with generic BTF emission for type data.
- Machine-description patterns call helpers like `bpf_output_call`, `bpf_output_move`, `bpf_expand_prologue`, `bpf_expand_epilogue`, `bpf_expand_cpymem`, and `bpf_expand_setmem`.

## Risks
- The file mixes target ABI policy, code emission, debugging metadata, and CO-RE support; regressions can appear in distant subsystems from a local edit.
- Many architectural restrictions are enforced here with errors or `sorry`, so mismatches with generic GCC expectations can fail late during expansion.
- CO-RE support depends on exact sequencing with BTF debug generation and no LTO; changes around debug-info plumbing are high risk.
- Address legitimacy and assembly printing both special-case `UNSPEC_CORE_RELOC`; divergence would produce invalid code or broken relocations.

## Test/Build Signals
- BPF backend build tests should cover both classic and CO-RE-enabled configurations.
- Codegen tests should verify:
  - operand printing in normal and pseudoc assembly dialects
  - no indirect-call acceptance unless `TARGET_XBPF` allows it
  - correct handling of helper calls, naked functions, frame sizes, and argument-count diagnostics
  - inline `memcpy`/`memmove`/`memset` threshold behavior
  - quoted section-name emission for libbpf-style program sections
- Debug-info tests should verify `.BTF.ext` func/line/core emission and the requirement that `-gbtf` implies or cooperates with `-mcore`.
