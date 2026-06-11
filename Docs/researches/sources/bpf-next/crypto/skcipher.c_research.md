# Research: sources/bpf-next/crypto/skcipher.c

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/skcipher.c`
- Purpose: core frontend for symmetric-key cipher (`skcipher`) algorithms plus the generic scatterlist walking machinery used by skcipher and AEAD data paths.
- Important symbols/config: walk engine `skcipher_walk_{virt,aead_encrypt,aead_decrypt,done}` with fast/copy/slow/diff modes; transform ops `crypto_skcipher_{setkey,encrypt,decrypt,export,import}`; type/registration helpers `crypto_skcipher_type`, `crypto_alloc_{skcipher,sync_skcipher}()`, `crypto_register_skcipher()`, and `skcipher_alloc_instance_simple()`.
- Dependencies/integration: uses scatterwalk, internal AEAD/cipher/skcipher APIs, and local helpers from `"skcipher.h"`; supports both native skcipher implementations and “lskcipher” backends, distinguished by `cra_type != &crypto_skcipher_type`.
- Risks/study notes: the walker’s `res` contract is subtle (`res > 0` means unprocessed bytes, negative means error), and misusing it can produce silent corruption or `-EINVAL`; key setup has special unaligned-buffer handling and `CRYPTO_TFM_NEED_KEY` state; sync allocation additionally rejects transforms whose request size exceeds `MAX_SYNC_SKCIPHER_REQSIZE`, protecting on-stack request users.
