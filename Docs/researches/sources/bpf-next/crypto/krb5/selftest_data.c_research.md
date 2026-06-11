# Research: sources/bpf-next/crypto/krb5/selftest_data.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/krb5/selftest_data.c`
Purpose: static RFC-derived test vectors for the Kerberos selftests. Important contents: `krb5_prf_tests`, `krb5_key_tests`, `krb5_enc_tests`, and `krb5_mic_tests`; vectors cover AES-SHA2 and Camellia profiles, with either split keys (`Ke`/`Ki`/`Kc`) or full base key `K0`. Dependencies: struct definitions and enctype constants come from `internal.h`. Integration role: data-only companion to `selftest.c`, terminating each array with a `.name == NULL` sentinel. Risks/study notes: the `'` prefix changes parsing semantics from hex to raw bytes, so vector authors must preserve that convention precisely.
