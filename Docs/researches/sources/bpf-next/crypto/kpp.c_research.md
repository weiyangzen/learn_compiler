# Research: sources/bpf-next/crypto/kpp.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/kpp.c`
- Purpose: provides the frontend type implementation for Key-agreement Protocol Primitives. It lets the crypto core allocate/register KPP algorithms and instances.
- Important symbols: `crypto_kpp_type` supplies the `crypto_type` vtable for KPP TFMs; `crypto_kpp_init_tfm()`/`crypto_kpp_exit_tfm()` call optional algorithm-specific init/exit hooks; exported helpers include `crypto_alloc_kpp()`, `crypto_grab_kpp()`, `crypto_has_kpp()`, `crypto_register_kpp()`, and `kpp_register_instance()`.
- Dependencies/integration: depends on `crypto/internal/kpp.h`, netlink reporting, procfs display hooks, and local `internal.h`. It mirrors the same frontend pattern used elsewhere in the crypto subsystem.
- Risks/study notes: there is little protocol logic here; it is subsystem infrastructure. Study it alongside `struct crypto_type` in `internal.h` to understand how new KPP algorithms plug into generic allocation and user reporting.
