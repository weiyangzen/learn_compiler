# Research: sources/bpf-next/samples/tsm-mr/tsm_mr_sample.c

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/tsm-mr/tsm_mr_sample.c`
- Purpose / key symbols: sample module exposing emulated TSM measurement registers through `tsm-mr`; defines static/config/RTMR/report-digest registers, implements `refresh` by SHA-512 hashing the structure prefix, and implements `write` by hash-extending selected registers according to their `mr_hash`.
- Dependencies / integration / risks / study notes: depends on `linux/tsm-mr.h`, the crypto SHA-2 helpers, miscdevice registration, and sysfs attribute-group creation from `tsm_mr_create_attribute_group`; integration role is a concrete producer of TSM measurement-register sysfs state; visible study point is the flag mix (`TSM_MR_F_NOHASH`, `LIVE`, `RTMR`) and crypto-agile aliases that share backing storage.
