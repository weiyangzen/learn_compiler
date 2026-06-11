# Research: sources/bpf-next/arch/s390/kernel/uv.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/uv.c`
- Common Ultravisor support for protected virtualization hosts/guests, including init, page state transitions, sysfs exposure, and secret-store helpers.
- Boot-preserved exports `prot_virt_guest`, `prot_virt_host`, and `uv_info` bridge boot code and runtime. `setup_uv()` reserves base storage and invokes `UVC_CMD_INIT_UV` on PV hosts.
- Page-state helpers include `uv_pin_shared()`, `uv_destroy[_folio/_pte]()`, `uv_convert_from_secure[_folio/_pte]()`, `__make_folio_secure()`, and `arch_make_folio_accessible()`. `PG_arch_1` is the local hint that a small folio may be secure/shared-sensitive.
- `s390_wiggle_split_folio()` is a helper for callers that need a small folio before secure conversion, handling writeback-triggered retries.
- Sysfs under `firmware/uv` exposes query metadata, installed key hashes, and PV host/guest booleans. Secret APIs include `uv_find_secret()` and `uv_retrieve_secret()`.
- Risks/study notes: firmware return codes are normalized into Linux errno values in many places; folio refcount freezing and writeback avoidance are central to correctness; sysfs availability depends on UV facility/call support bits.
