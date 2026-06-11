# Research: sources/bpf-next/drivers/nvme/host/auth.c

Source group: `group-002931-e277bb8f6abf`
Grouped report: `Docs/researches/groups/group-002931-e277bb8f6abf_research.md`

## `sources/bpf-next/drivers/nvme/host/auth.c`
- Purpose: host-side DH-HMAC-CHAP protocol engine for NVMe-oF controllers, including secure concatenation to TLS PSKs.
- Important symbols/config: `struct nvme_dhchap_queue_context`, workqueues/pools, message builders/parsers (`nvme_auth_set_dhchap_*`, `nvme_auth_process_dhchap_*`), queue worker `nvme_queue_auth_work()`, control entry points `nvme_auth_negotiate()`, `nvme_auth_wait()`, `nvme_auth_init_ctrl()`, `nvme_auth_free()`.
- Dependencies/integration: builds on `drivers/nvme/common/auth.c`, NVMe Fabrics command submission, controller options (`dhchap_secret`, `dhchap_ctrl_secret`, `concat`, `tls_key`, queue counts), and keyring refresh helpers. Admin queue auth can additionally derive and install a generated TLS PSK.
- Risks/study notes: queue contexts cache DH state and sensitive buffers and must be reset/freed carefully. Authentication failures are often translated to protocol-specific status plus transport error, and secure concatenation is admin-queue-only and depends on successful session-key negotiation.
