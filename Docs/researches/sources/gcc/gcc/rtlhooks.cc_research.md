# Research: sources/gcc/gcc/rtlhooks.cc

## Purpose
`rtlhooks.cc` provides the generic RTL hook table and baseline implementations for lowpart extraction and register-value queries. It is the default middle-end behavior used when targets or passes do not install more specialized RTL hooks.

## Important APIs/Data Structures
- `const struct rtl_hooks general_rtl_hooks = RTL_HOOKS_INITIALIZER;` is the immutable baseline used to restore defaults.
- `struct rtl_hooks rtl_hooks = RTL_HOOKS_INITIALIZER;` is the active mutable hook table consulted by RTL analyses.
- `gen_lowpart_general(machine_mode mode, rtx x)` produces a lowpart view/value, handling cases that `gen_lowpart_common` cannot.
- `reg_num_sign_bit_copies_general`, `reg_nonzero_bits_general`, and `reg_truncated_to_mode_general` are default "no special knowledge" hook implementations returning `NULL` or `false`.
- `gen_lowpart_if_possible(machine_mode mode, rtx x)` is a non-emitting variant that only succeeds when a legal lowpart can be represented directly.

## Control Flow
- Both hook globals are statically initialized from `RTL_HOOKS_INITIALIZER`.
- `gen_lowpart_general` first tries `gen_lowpart_common`. If that succeeds, it returns immediately. Otherwise it handles two fallback families:
  - For `REG` or `SUBREG`, it copies the value to a register with `copy_to_reg`, retries `gen_lowpart_common`, and asserts success.
  - For `MEM`, it may force the memory to a register before reload when truncation is a no-op and the object fits in a word; otherwise it computes `byte_lowpart_offset` and returns `adjust_address`.
- The three register-knowledge hooks are conservative defaults: they report no rewritten expression and no truncation facts.
- `gen_lowpart_if_possible` mirrors the first `gen_lowpart_common` fast path, then:
  - For `MEM`, it adjusts the address without validation-side effects, rejects the result if the new address is not legal in the memory's address space, and otherwise returns it.
  - For non-`SUBREG` register-like objects, it validates whether a lowpart `SUBREG` is legal and constructs one if so.
  - Otherwise it returns `0`.

## Dependencies
- Includes core RTL and backend infrastructure headers such as `function.h`, `rtl.h`, `emit-rtl.h`, `recog.h`, `explow.h`, `target.h`, `memmodel.h`, and `insn-config.h`.
- Uses helper routines/macros `gen_lowpart_common`, `copy_to_reg`, `force_reg`, `adjust_address`, `adjust_address_nv`, `memory_address_addr_space_p`, `validate_subreg`, and `gen_lowpart_SUBREG`.
- Uses reload state (`reload_completed`) and mode/query helpers like `GET_MODE_SIZE`, `TRULY_NOOP_TRUNCATION_MODES_P`, and `byte_lowpart_offset`.

## Integration Points
- `rtl_hooks` is read by `rtlanal.cc` when deriving nonzero-bit and truncation facts for registers.
- Passes that temporarily customize lowpart or register-value reasoning can overwrite members of `rtl_hooks` and later restore from `general_rtl_hooks`.
- Generic RTL lowering and expansion code can call `gen_lowpart_general`/`gen_lowpart_if_possible` directly when target-specific lowering is not needed.

## Risks
- `gen_lowpart_general` may emit new registers via `copy_to_reg` or `force_reg`, so callers must be in a context where RTL emission is legal.
- The default register-knowledge hooks intentionally provide no extra information; missed target overrides can degrade optimization quality even if correctness remains intact.
- Address adjustment for `MEM` lowparts assumes `byte_lowpart_offset` semantics match target layout and endianness requirements.

## Test/Build Signals
- The file's globals are central enough that link/build failures surface quickly.
- `gcc_assert` in `gen_lowpart_general` catches unexpected inability to materialize a lowpart after forcing to a register.
- Behavioral coverage comes indirectly from many backend passes that use lowpart formation and from `rtlanal.cc` queries that read `rtl_hooks`.
