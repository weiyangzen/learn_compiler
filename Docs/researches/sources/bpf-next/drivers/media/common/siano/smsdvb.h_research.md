# Research: sources/bpf-next/drivers/media/common/siano/smsdvb.h

Source group: `group-002102-1a89837a35bf`
Grouped report: `Docs/researches/groups/group-002102-1a89837a35bf_research.md`

## `sources/bpf-next/drivers/media/common/siano/smsdvb.h`
- Private glue header for the DVB layer: defines `smsdvb_client_t`, debugfs printer callback types, and the reverse-engineered `RECEPTION_STATISTICS_PER_SLICES_S` layout used for `MSG_SMS_HO_PER_SLICES_IND`.
- Its main integration role is to bind `smscore` callbacks, DVB objects, and optional debugfs together; the most important study point is that `RECEPTION_STATISTICS_PER_SLICES_S` is explicitly reconstructed from observed firmware behavior, so any firmware ABI drift here would silently corrupt stats decoding.
