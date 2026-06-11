# Research: sources/bpf-next/include/linux/stackprotector.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/stackprotector.h`
- Purpose / key symbols / deps: stack-canary setup surface. Defines `CANARY_MASK` based on word size/endian, `get_random_canary()`, and conditionally includes arch boot init hook `boot_init_stack_canary()` when stack protector or arm64 pointer auth is enabled.
- Integration / risks / study notes: the main visible policy is zeroing one canary byte on 64-bit to blunt unterminated-string leaks. Risk is architecture dependence: actual installation is in `asm/stackprotector.h`, and without relevant config the init hook is a no-op.
