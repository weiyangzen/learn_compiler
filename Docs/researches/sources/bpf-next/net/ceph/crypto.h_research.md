# Research: sources/bpf-next/net/ceph/crypto.h

Source group: `group-004043-c2b1b93c5c81`
Grouped report: `Docs/researches/groups/group-004043-c2b1b93c5c81_research.md`

## `sources/bpf-next/net/ceph/crypto.h`
- Purpose: declares Ceph crypto key structure, size limits, and crypto API surface shared across libceph auth and messenger code.
- Important symbols and deps: `CEPH_MAX_KEY_LEN`, `CEPH_MAX_CON_SECRET_LEN`, `struct ceph_crypto_key` with AES vs AES256KRB5 union state, and prototypes for key lifecycle, `ceph_crypt*`, HMAC, and armor helpers.
- Integration, risks, study notes: this header is the contract tying `auth_x.c`, `ceph_common.c`, and `crypto.c` together; the union layout and fixed `krb5_tfms[3]` size must remain consistent with the usage arrays in CephX.
