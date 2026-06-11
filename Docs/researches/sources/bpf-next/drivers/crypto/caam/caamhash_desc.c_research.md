# Research: sources/bpf-next/drivers/crypto/caam/caamhash_desc.c

Source group: `group-001226-5845ef9fe6b3`
Grouped report: `Docs/researches/groups/group-001226-5845ef9fe6b3_research.md`

## `sources/bpf-next/drivers/crypto/caam/caamhash_desc.c`
Purpose: Low-level shared-descriptor constructors for CAAM hash and symmetric-key-hash operations.

- Important symbols:
  - `cnstr_shdsc_ahash()` builds MDHA/HMAC descriptors for `INIT`, `UPDATE`, `FINALIZE`, and `INITFINAL`.
  - `cnstr_shdsc_sk_hash()` builds class-1 descriptors for XCBC/CMAC-style hashing.

- Key logic:
  - `cnstr_shdsc_ahash()` conditionally loads/imports HMAC key material, optionally restores prior context, executes the class-2 operation, consumes variable-length input, and stores either digest or updated running context.
  - For era < 6 it uses `append_key_as_imm()` with split-key padding; newer eras use `append_proto_dkp()`.
  - `cnstr_shdsc_sk_hash()` handles the “shared key/context already loaded” jump, restores context for update/finalize, and stores algorithm-specific state. XCBC additionally persists `K1` with `append_fifo_store()` on init.

- Dependencies/integration:
  - Consumed by both `caamhash.c` and the QI2 hash code in `caamalg_qi2.c`.
  - Relies on callers to have filled `alginfo` correctly (`algtype`, key pointers/DMA, padded key length, correct context length).

- Risks/study notes:
  - `import_ctx` and `state` must match the caller’s request phase; using the wrong combination would feed stale or uninitialized context to hardware.
  - Descriptor behavior is highly stateful but encoded as append-only command streams, so these functions are the right place to study CAAM programming model details.
