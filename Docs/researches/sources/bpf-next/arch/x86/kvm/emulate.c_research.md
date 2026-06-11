# Research: sources/bpf-next/arch/x86/kvm/emulate.c

Source group: `group-000934-04382dee8f05`
Grouped report: `Docs/researches/groups/group-000934-04382dee8f05_research.md`

## `sources/bpf-next/arch/x86/kvm/emulate.c`

- Purpose: generic x86 instruction decoder/emulator used when KVM must emulate guest instructions, especially memory, control-register, system, string, and selected SIMD/FPU instructions.
- Important symbols:
  - Dense opcode metadata system:
    - operand enums (`Op*`), flag bits (`ModRM`, `Lock`, `Priv`, `PageTable`, `ShadowStack`, etc.), and `struct opcode`/`group_*` tables define decode behavior declaratively.
    - `opcode_table`, `twobyte_table`, `opcode_map_0f_38` describe supported one-, two-, and selected three-byte opcodes.
  - Decode path:
    - `x86_decode_insn()` parses prefixes, VEX, opcode maps, ModRM/SIB, immediates, operands, and CET-sensitive instruction classes.
    - `decode_modrm()`, `decode_operand()`, `decode_imm()`, `x86_decode_avx()` are the core helpers.
  - Execution path:
    - `x86_emulate_insn()` performs permission/intercept checks, memory fetches, instruction execution, writeback, REP-string restart handling, and exception propagation.
    - `writeback()`, `segmented_{read,write,cmpxchg}()`, `read_emulated()` are core data-path helpers.
  - Architectural state helpers:
    - `emulator_recalc_and_set_mode()`, `assign_eip*()`, `__linearize()` enforce mode, segmentation, canonicality, and alignment.
    - `__load_segment_descriptor()` / task-switch helpers implement complex descriptor-table semantics.
  - Inline-asm ALU/FPU implementations:
    - `EM_ASM_*` macros generate arithmetic/bit op handlers using host instructions.
    - FPU/SIMD handlers include `em_fninit`, `em_fxsave`, `em_fxrstor`, `em_xsetbv`, `em_cpuid`, `em_rdmsr`, `em_wrmsr`, etc.
- Dependencies/configuration:
  - Depends on `x86_emulate_ops` callbacks for register/segment/CR/MSR access, memory and PIO, intercept delivery, CPUID, MMU actions, and virtualization-specific permission checks.
  - Pulls in KVM FPU helpers, PMU, CET/IBT/shadow-stack MSRs, VMware backdoor behavior, and x86 descriptor/task-state structures.
  - Many paths are `CONFIG_X86_64`-sensitive; AVX/SSE/MMX behavior depends on CR0/CR4/XCR0 and guest CPUID.
- Integration role:
  - Sits on a critical boundary between hardware execution and KVM exits; translates architected x86 behavior into callback-driven state updates and guest-visible exceptions.
  - Also informs KVM policy via helpers like `x86_page_table_writing_insn()` and `emulator_can_use_gpa()`.
- Risks:
  - Extremely stateful: correctness depends on consistent interaction among decode flags, operand types, prefix handling, and callback semantics.
  - CET handling is intentionally conservative: many IBT/shadow-stack-affected branches return `EMULATION_FAILED` rather than partially emulate.
  - String emulation, cached reads, and restart behavior are subtle; re-emulation ordering assumptions are documented in `read_emulated()`.
  - Segment/task-switch logic is complex and privilege-sensitive; bugs here become architectural correctness or security issues.
  - AVX/SSE/MMX emulation mixes decode-time feature gating with runtime CR/XCR checks and host FPU access, so invariants are easy to violate.
- Study notes:
  - Best reading order: operand/flag definitions -> `x86_decode_insn()` -> `x86_emulate_insn()` -> specific `em_*` helpers of interest.
  - The visible chunk already covers most of the emulator’s core architecture; focus on metadata-driven decode plus callback-based execution rather than memorizing every opcode table entry.
