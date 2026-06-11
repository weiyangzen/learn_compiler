# Research: sources/bpf-next/fs/smb/client/smbdirect.c

Source group: `group-003666-3853acfbe093`
Grouped report: `Docs/researches/groups/group-003666-3853acfbe093_research.md`

## `sources/bpf-next/fs/smb/client/smbdirect.c`
- Purpose: SMBDirect/RDMA transport adapter for the CIFS client, including connection setup, reconnect, negotiated parameter handling, send/recv, and memory registration for RDMA read/write offload.
- Important symbols/configuration:
  - Global module-tunable transport defaults: `smbd_receive_credit_max`, `smbd_send_credit_target`, `smbd_max_send_size`, `smbd_max_fragmented_recv_size`, `smbd_max_receive_size`, `smbd_keep_alive_interval`, `smbd_max_frmr_depth`, `rdma_readwrite_threshold`.
  - Ports: tries `SMBD_PORT` 5445 first, then `SMB_PORT` 445 with device-family restrictions.
  - Logging control via module params `smbd_logging_class` and `smbd_logging_level`.
  - Connection lifecycle: `_smbd_get_connection()`, `smbd_get_connection()`, `smbd_reconnect()`, `smbd_destroy()`.
  - Data plane: `smbd_recv()`, `smbd_send()`, `smbd_post_send_full_iter()`.
  - MR helpers: `smbd_register_mr()`, `smbd_mr_fill_buffer_descriptor()`, `smbd_deregister_mr()`.
- Dependencies:
  - Depends on the generic kernel `smbdirect` socket API (`linux/smbdirect.h`).
  - Upper-layer SMB request shape comes from `struct smb_rqst` and `smb_rqst_len()` from SMB2 transport code.
- Integration role: used by SMB2 read/write code when `CONFIG_CIFS_SMB_DIRECT` is enabled and policy checks allow RDMA offload. It supplies the alternate transport and MR management behind `smb3_use_rdma_offload()`.
- Risks:
  - Transport limits and negotiated sizes directly constrain payload fragmentation and can reject oversized requests.
  - Error handling combines batch-send failures and later pending-send drain failures; upper layers must treat `-EAGAIN` carefully.
  - Reconnect destroys and recreates transport state wholesale.
- Study notes: pair this with the `CONFIG_CIFS_SMB_DIRECT` branches in `smb2pdu.c`; that is where the RDMA descriptors and MR lifetime rules are consumed.
