# Research: sources/bpf-next/kernel/bpf/crypto.c

Source group: `group-003902-7b6d28da16f9`
Grouped report: `Docs/researches/groups/group-003902-7b6d28da16f9_research.md`

## `sources/bpf-next/kernel/bpf/crypto.c`
- Purpose: defines BPF-managed crypto contexts and encrypt/decrypt kfuncs, plus an internal registry for pluggable crypto “types”.
- Important symbols: `struct bpf_crypto_params`, `struct bpf_crypto_ctx`, `bpf_crypto_register_type/unregister_type`, `bpf_crypto_ctx_create/acquire/release`, `bpf_crypto_encrypt/decrypt`, `bpf_crypto_crypt`.
- Configuration/details: `bpf_crypto_ctx_create()` requires `params__sz == sizeof(struct bpf_crypto_params)`, zeroed `reserved[]`, valid `key_len`, supported `type/algo`, and consistent `authsize` vs `type->setauthsize`. Creation is marked `KF_SLEEPABLE`.
- Dependencies: `struct bpf_crypto_type` callbacks from `<linux/bpf_crypto.h>`, module refcounting via `try_module_get/module_put`, dynptr internals, RCU, kernel crypto API.
- Integration role: separates “init” kfuncs (context create/acquire/release) from datapath kfuncs (encrypt/decrypt). Encryption/decryption is registered for `SCHED_CLS`, `SCHED_ACT`, and `XDP`; creation is registered only for `SYSCALL`.
- Risks: context creation can fail for many policy reasons and returns details only through `*err`. `bpf_crypto_ctx_acquire()` can return `NULL` on a dead object. `bpf_crypto_crypt()` rejects readonly dst dynptrs, length mismatches, and wrong `siv` length (`ivsize + statesize`).
- Study notes: the core pattern is “module-pinned algorithm type + refcounted context + dynptr-backed IO”. The include of `bpf_mem_alloc.h` is visible but this implementation uses `kzalloc_obj/kfree` plus RCU, not the cpumask-style allocator.
