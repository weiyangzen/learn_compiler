# Research: sources/bpf-next/drivers/crypto/ccree/cc_hw_queue_defs.h

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_hw_queue_defs.h`
- Purpose: descriptor ABI for the hardware command queue. It defines descriptor word layout, data-flow enums, setup operations, and the inline packers used by all engine submissions.
- Important symbols: `struct cc_hw_desc` is the 6-word hardware descriptor. Enums `cc_dma_mode`, `cc_flow_mode`, `cc_setup_op`, `cc_hash_conf_pad`, and `cc_hash_cipher_pad` encode most descriptor semantics.
- Key helpers: `hw_desc_init()`, `set_din_type()`, `set_dout_type()`, `set_flow_mode()`, `set_cipher_mode()`, `set_hash_cipher_mode()`, `set_setup_mode()`, `set_key_size_aes()`, `set_cipher_do()`, and `set_queue_last_ind_bit()`.
- Integration role: `cc_hash.c`, `cc_request_mgr.c`, and `cc_sram_mgr.c` all build sequences through these helpers rather than writing descriptor words directly. `set_hash_cipher_mode()` also toggles the SM3 engine via `set_aes_xor_crypto_key()`.
- Dependencies: field masks come from `cc_kernel_regs.h`; `FIELD_PREP` / `GENMASK` are used heavily to pack register-defined bit ranges.
- Risks: helpers do not validate size ranges or mode compatibility, so malformed callers can emit descriptors the hardware will accept but misinterpret. The semantics of `set_din_const()` are non-obvious because it uses the SRAM DMA mode plus a const-value flag.
- Study notes: map `WORD0..WORD5` to `CC_DSCRPTR_QUEUE_WORD0..5` in `cc_kernel_regs.h`; that makes later descriptor dumps in the request manager readable.
