# Research: sources/bpf-next/tools/testing/selftests/mm/pkey-arm64.h

Source group: `group-004636-d7b46983100b`
Grouped report: `Docs/researches/groups/group-004636-d7b46983100b_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/pkey-arm64.h`
Purpose: arm64-specific protection-key abstraction used by the generic pkey tests. It defines syscall numbers, permission encodings in `POR_EL0`, helpers like `__read_pkey_reg()`, `__write_pkey_reg()`, `set_pkey_bits()`, `get_pkey_bits()`, and `aarch64_write_signal_pkey()` for signal-frame mutation. Dependencies are `vm_util.h` and arm64 signal-frame parsing from `../arm64/signal/testcases/testcases.h`; `cpu_has_pkeys()` is stubbed to `1`, so kernel capability probing is deferred to allocation tests. Study notes: arm64 uses 4 bits per key and encodes access state differently from x86/powerpc; unsupported subpage helper `malloc_pkey_with_mprotect_subpage()` deliberately returns `PTR_ERR_ENOTSUP`.
