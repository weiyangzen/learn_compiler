# Research: sources/bpf-next/include/linux/fsl/bestcomm/bestcomm.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/bestcomm/bestcomm.h`
Purpose: public generic BestComm task/BD queue API.
Key symbols/config: `struct bcom_bd`, `struct bcom_task`, task enable/disable externs, queue helpers (`bcom_queue_empty/full`), descriptor access (`bcom_get_bd`), and producer/consumer helpers (`bcom_prepare_next_buffer`, `bcom_submit_next_buffer`, `bcom_retrieve_buffer`).
Dependencies/integration: common API consumed by task-specific ATA/FEC/general-BD drivers.
Risks/study notes: ring indices are manually managed and rely on `mb()` before setting `BCOM_BD_READY`; ordering bugs would corrupt DMA visibility. `bcom_get_bd()` intentionally pointer-arithmetics across variable-size descriptors.
