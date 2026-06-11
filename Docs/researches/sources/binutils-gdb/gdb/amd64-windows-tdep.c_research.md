# Research: sources/binutils-gdb/gdb/amd64-windows-tdep.c

Source group: `group-000279-4df4f84ecf2e`
Grouped report: `Docs/researches/groups/group-000279-4df4f84ecf2e_research.md`

## `sources/binutils-gdb/gdb/amd64-windows-tdep.c`
- Implements most Windows/Cygwin AMD64 ABI behavior: inferior dummy calls, return-value rules, SEH-based unwinding, prologue/trampoline skipping, and OSABI registration.
- Calling-convention code centers on `amd64_windows_dummy_call_integer_regs`, `amd64_windows_passed_by_*`, `amd64_windows_push_arguments`, and `amd64_windows_push_dummy_call`; it models Win64 register args, shadow space, hidden struct-return pointer, and the varargs rule that FP args must also be mirrored in integer registers.
- Unwinding is SEH-driven: `amd64_windows_find_unwind_info` locates `.pdata` entries, `amd64_windows_frame_decode_insns` interprets PE unwind opcodes into saved-register addresses, and `amd64_windows_frame_unwind` exposes them through `frame_unwind` callbacks.
- Core/native integration uses hardcoded `amd64_windows_gregset_reg_offset`, `AMD64_WINDOWS_SIZEOF_GREGSET`, `windows_core_xfer_shared_libraries`, and OSABI sniffers for PE/COFF Windows plus ELF Cygwin cores.
- Risks are visible in the hand-decoded epilogue logic: it is highly opcode-specific, explicitly does not handle all forms (`jmp qword ptr imm32` is noted unhandled), and the implementation contains suspicious opcode/address details such as `case 0xec` for the documented `jmp rel32` form and the `rep; ret` check reading from `pc + 2`, both worth verifying during deeper study.
- Study note: `amd64_windows_init_abi_common` deliberately appends the SEH unwinder while still relying on earlier DWARF unwinders where available, so Windows unwinding precedence is intentionally mixed rather than SEH-only.
