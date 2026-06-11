# Research: sources/bpf-next/drivers/gpu/host1x/hw/channel_hw.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/channel_hw.c`
Implements hardware-specific job programming: translating waits, setclass/stream-ID setup, gather submission, syncpoint base synchronization, gather filtering, MLOCK handling, and final submit sequencing with fences. Key symbols are `submit_wait`, `submit_setclass`, `submit_gathers`, `channel_program_cdma`, and `channel_submit`; dependencies include opcodes, syncpoints, fences, CDMA, IOMMU stream IDs, and tracepoints. Integration role: this is where a prepared `host1x_job` becomes actual push-buffer opcodes. Risks/study notes: the >=6 path is much more complex due to stream IDs and MLOCKs; prefence handling and idle-fence increments are easy places to misread.
