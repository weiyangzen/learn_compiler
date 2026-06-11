# Research: sources/bpf-next/drivers/nfc/nfcmrvl/fw_dnld.h

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/nfcmrvl/fw_dnld.h`
- Purpose: shared firmware-download ABI and runtime state for the Marvell driver family.
- Important symbols/config: on-disk magic `NFCMRVL_FW_MAGIC`, helper protocol constants (`HELPER_CMD_PACKET_FORMAT`, `HELPER_ACK_PACKET_FORMAT`), packed config structs per PHY, top-level firmware header `struct nfcmrvl_fw`, and runtime context `struct nfcmrvl_fw_dnld`.
- Dependencies: Linux workqueue/timer/SKB infrastructure and NFC firmware-name sizing.
- Integration role: defines the file layout consumed by `fw_dnld.c` and the `priv->fw_dnld` state embedded in `struct nfcmrvl_private`.
- Risks: the packed firmware structs have no explicit endian annotations, so the format is implicitly host-/protocol-endian aware. The union field `void *config` inside an on-disk structure is unusual; it is only used as a typed view, but it makes the ABI look pointer-shaped even though the serialized bytes are really transport configs.
- Study notes: `bootrom`, `helper`, and `firmware` all share the same `nfcmrvl_fw_binary_config` layout, letting the downloader switch transport parameters between stages.
