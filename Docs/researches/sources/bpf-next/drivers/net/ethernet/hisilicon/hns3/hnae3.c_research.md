# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hnae3.c

Source group: `group-002463-ea012a1f58c4`
Grouped report: `Docs/researches/groups/group-002463-ea012a1f58c4_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hnae3.c`
Implements the HNAE3 core framework that matches AE algorithms, AE devices, and clients, and manages init/uninit ordering across PF/VF-style components. Key symbols are the three global lists, `hnae3_register/unregister_{client,ae_algo,ae_dev}()`, `hnae3_init_client_instance()`, `hnae3_uninit_client_instance()`, and the unload/SR-IOV coordination helpers. Dependencies include PCI ID matching, device locking for SR-IOV disable, list/mutex primitives, and the bitfield helpers/flags exposed by `hnae3.h`; this file is the framework glue underneath HNS3 PF/VF drivers. Risks/study points: registration is serialized by coarse global mutexes, duplicate client types are silently ignored rather than rejected hard, partial init failures are logged but often do not abort global registration, and client/device lifecycle correctness depends on flag bits being set consistently by lower layers.
