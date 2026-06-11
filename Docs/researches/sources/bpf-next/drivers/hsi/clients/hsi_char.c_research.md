# Research: sources/bpf-next/drivers/hsi/clients/hsi_char.c

Source group: `group-001873-b8db902c8944`
Grouped report: `Docs/researches/groups/group-001873-b8db902c8944_research.md`

## `sources/bpf-next/drivers/hsi/clients/hsi_char.c`
Purpose: generic HSI/SSI character driver exposing up to 16 channel device minors per HSI client. It gives userspace direct framed/stream read/write access plus ioctls for RX/TX config, break send/receive, reset, and wake-line PM control.

Important symbols/configuration: `HSC_DEVS`, `HSC_MSGS`, major/minor encoding macros, `max_data_size` module param; structs `hsc_channel` and `hsc_client_data`; message pool/list helpers; completion/destructor callbacks for RX/TX and break handling; config ioctls `HSC_SET_RX`, `HSC_SET_TX`, etc.; open/release reference counting with `hsi_claim_port`/`hsi_release_port`.

Dependencies: HSI core API, userspace ABI header `linux/hsi/hsi_char.h`, standard char-device/cdev infrastructure, scatterlist-backed `hsi_msg` buffers.

Integration role: this is the generic low-level client path, unlike `cmt_speech`’s protocol-specific shared-memory interface. Each HSI client gets a cdev spanning 16 minors, one per logical channel, and open file descriptors issue one outstanding read and one outstanding write at a time using preallocated `hsi_msg` buffers.

Risks: per-channel concurrency is intentionally strict (`HSC_CH_READ`, `HSC_CH_WRITE`, `HSC_CH_OPEN`, `HSC_CH_WLINE`), so userspace must tolerate `-EBUSY`; interruption paths flush the whole HSI client, affecting other channels on the same port; break reception broadcasts a zero-length completion to all reading channels; device numbering only reserves 2 bits each for controller and port IDs in the base-minor calculation, so scaling assumptions are hard-coded.

Study notes: the core pattern is “one channel, small fixed message pool, blocking async completion.” The break-handling path is worth attention because it mixes control signaling with queued read semantics.
