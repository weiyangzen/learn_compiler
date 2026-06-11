# Research: sources/bpf-next/include/linux/nvme-auth.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nvme-auth.h`
- Purpose: declares NVMe DH-HMAC-CHAP and PSK-related helper APIs used by NVMe authentication flows.
- Important symbols/config: `struct nvme_dhchap_key`, HMAC and DH-group lookup helpers, `struct nvme_auth_hmac_ctx`, HMAC init/update/final APIs, key parse/transform/allocation helpers, challenge augmentation, DH private/public/session key generation, PSK/digest/TLS-PSK derivation.
- Dependencies/integration: depends on kernel crypto KPP and SHA2 HMAC contexts; this is a support layer underneath NVMe fabrics auth command handling.
- Risks/study notes: the header exposes variable-sized key structures and size helpers, so allocation-size correctness matters; hash/group IDs must align with `linux/nvme.h` auth protocol constants.
