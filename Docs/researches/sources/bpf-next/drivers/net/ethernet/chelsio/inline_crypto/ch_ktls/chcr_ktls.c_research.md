# Research: sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_ktls.c

Source group: `group-002440-9d680bc1e50f`
Grouped report: `Docs/researches/groups/group-002440-9d680bc1e50f_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/chcr_ktls.c`
- Purpose: Chelsio kTLS NIC offload ULD for transmit-side TLS record handling. It wires Linux `tlsdev_ops`/CXGB4 ULD callbacks to hardware connection setup, TCB programming, TLS record segmentation, and teardown.
- Important symbols: `chcr_ktls_dev_add()`/`chcr_ktls_dev_del()` manage per-socket offload state; `chcr_ktls_save_keys()` builds inline key context and GHASH subkey; `chcr_setup_connection()` plus `chcr_ktls_cpl_act_open_rpl()` establish a TP TCB; `chcr_init_tcb_fields()` and `chcr_ktls_xmit_tcb_cpls()` keep TP TCP state synchronized; `chcr_ktls_xmit_wr_complete()`, `chcr_ktls_xmit_wr_short()`, `chcr_ktls_tx_plaintxt()`, and `chcr_ktls_sw_fallback()` implement full-record, partial-record, plaintext-header, and software-encrypted send paths.
- Dependencies: Linux TLS TX record tracking (`tls_get_record`, `tls_encrypt_skb`, `tls_offload_context_tx`), CXGB4 TID/L2T/CLIP/SGE interfaces, AES helpers for GHASH-H derivation, and Chelsio CPL/ULPTX descriptor formats from included headers.
- Integration role: registered through `chcr_ktls_uld_info` as `CXGB4_ULD_KTLS`; `tx_handler` receives offloaded TX skbs, `rx_handler` only handles control replies (`CPL_ACT_OPEN_RPL`, `CPL_SET_TCB_RPL`), and `tls_dev_add`/`tls_dev_del` attach driver-private state into `TLS_DRIVER_STATE_SIZE_TX`.
- Risks: RX offload is explicitly unsupported; `chcr_ktls_save_keys()` only accepts `TLS_CIPHER_AES_GCM_128`; `chcr_ktls_check_tcp_options()` claims to allow timestamps but actually rejects every option except `NOP`; `chcr_ktls_xmit_tcb_cpls()` forgets to store the return value of one `chcr_write_cpl_set_tcb_ulp()` call for `TCB_RCV_WND_W`, which makes ring-pointer advancement easy to get wrong; open/init waits use fixed 30 second timeouts and rely on `open_state`/`pending_close` races being resolved correctly.
- Study notes: the file’s core idea is “use full AES-GCM only when the record tail is present; otherwise send partial pieces with AES-CTR and explicit IV construction.” Follow `tx_info->record_no`, `prev_seq`, and `tls_record_info` carefully when reading the data path.
