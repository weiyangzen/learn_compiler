# Research: sources/bpf-next/crypto/internal.h

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/internal.h`
- Purpose: central internal crypto API header shared by frontend implementations. It defines `struct crypto_type`, larval/test infrastructure, and many internal allocation/registration helpers.
- Important symbols: `struct crypto_larval` models placeholder algorithms awaiting resolution/testing; `struct crypto_type` is the frontend vtable for cipher/hash/kpp/etc. type-specific behavior; helpers such as `crypto_find_alg()`, `crypto_alloc_tfm_node()`, `crypto_mod_get()`, and `crypto_notify()` define the internal object lifecycle.
- Dependencies/integration: this is core plumbing used by many files in this group (`hash.h`, `kpp.c`, etc.). It also exposes boot-test gating via `crypto_boot_test_finished()` using a static key when selftests are built in.
- Risks/study notes: this header is architecture for the crypto subsystem, not algorithm code. Study `crypto_type` fields carefully; they explain why files like `kpp.c` mostly fill a type descriptor and let shared allocation code do the rest.
