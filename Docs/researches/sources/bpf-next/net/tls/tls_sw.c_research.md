# Research: sources/bpf-next/net/tls/tls_sw.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/tls/tls_sw.c`
- Purpose: software TLS data path implementation for TX encryption, RX decryption, record framing, zero-copy/splice support, and BPF sockmap interaction.
- Important symbols/config: TX centers on `tls_sw_sendmsg_locked()`, `tls_push_record()`, `tls_do_encryption()`, async completion `tls_encrypt_done()`, and `struct tls_rec`. RX centers on `tls_sw_recvmsg()`, `tls_rx_one_record()`, `tls_decrypt_sg()`, `tls_decrypt_sw()`, and `tls_decrypt_device()`. `init_prot_info()` derives protocol sizes from `tls_crypto_info`.
- Dependencies: crypto AEAD API, `strparser` output from `tls_strp.c`, socket memory accounting, BPF psock verdict APIs, device-offload helpers, and control-plane setup from `tls_main.c`.
- Integration role: this is the bulk data-plane engine used when SW TLS is selected, with fallbacks and mixed interaction for hardware-decrypted RX and hardware TX offload decisions made earlier.
- Risks: highest-complexity file in the set. Async crypto completion, partial records, SG cloning/splitting, TLS 1.3 padding/content-type handling, and BPF redirection/drop paths all manipulate ownership and accounting. Error paths often convert crypto/data corruption into socket error state.
- Study notes: separate TX and RX when reading. For TX: follow `tls_sw_sendmsg()` -> open record assembly -> encryption -> `tls_tx_records()`. For RX: follow `tls_sw_recvmsg()` -> `tls_rx_rec_wait()` -> `tls_rx_one_record()` -> copy/zc handling -> `rx_list`.
