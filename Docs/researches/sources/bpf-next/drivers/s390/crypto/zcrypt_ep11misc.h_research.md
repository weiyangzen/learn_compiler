# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_ep11misc.h

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_ep11misc.h`
Purpose: public EP11 misc interface and secure keyblob layout definitions. Important symbols/configuration: EP11 API ordinals `V1/V4/V6`, blob magic/attribute constants, token version values matching pkey key types, packed `struct ep11keyblob`, `is_ep11_keyblob`, info structs `ep11_card_info`/`ep11_domain_info`, and exported helper prototypes. Dependencies/integration: included by the CEX4 driver and EP11 helper implementation; interfaces bridge EP11 key material to pkey/protected-key consumers. Risks/study notes: struct layout is protocol ABI, `wkvp` is 16 bytes in the blob while domain info stores 32-byte WKVPs, so callers must be precise about which representation they compare.
