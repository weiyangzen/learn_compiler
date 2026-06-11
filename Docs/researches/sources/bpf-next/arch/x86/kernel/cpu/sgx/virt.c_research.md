# Research: sources/bpf-next/arch/x86/kernel/cpu/sgx/virt.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/sgx/virt.c`
- Purpose: `/dev/sgx_vepc` support for KVM plus exported helpers to execute `ECREATE`/`EINIT` on behalf of guests.
- Important symbols: `struct sgx_vepc`, fault path `__sgx_vepc_fault()` / `sgx_vepc_fault()`, cleanup flows `sgx_vepc_remove_all()` / `sgx_vepc_release()`, device init `sgx_vepc_init()`, exports `sgx_virt_ecreate()` and `sgx_virt_einit()`.
- Dependencies/integration: allocates real EPC pages from the shared SGX pool, tracks them in an xarray per virtual EPC file, and cooperates with KVM through exported symbols and the optional build target.
- Risks/study notes: SECS pages can become “zombies” across vEPC instances if children live elsewhere; guest/userspace pointers are only sanity-checked with `access_ok()`/`WARN_ON_ONCE`; `REMOVE_ALL` may need retries when child pages still pin SECS.
