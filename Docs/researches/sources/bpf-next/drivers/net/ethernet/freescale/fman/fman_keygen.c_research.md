# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_keygen.c

Source group: `group-002455-b82651605af1`
Grouped report: `Docs/researches/groups/group-002455-b82651605af1_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_keygen.c`
Hard-coded KeyGen/receive-hashing driver for FMan. It initializes the KeyGen block, manages scheme slots, programs indirect scheme registers, binds schemes to hardware ports, and exposes a small API for per-port hashing setup.

Important symbols/configuration:
- MMIO layouts: `struct fman_kg_regs`, `struct fman_kg_scheme_regs`, `struct fman_kg_pe_regs`.
- Driver state: `struct keygen_scheme` and `struct fman_keygen`.
- Public APIs: `keygen_init()` and `keygen_port_hashing_init()`.
- Hard-coded hashing behavior:
  - symmetric hashing default disabled,
  - fixed extraction fields in `DEFAULT_HASH_KEY_EXTRACT_FIELDS`,
  - default IPv4/L4 fallback values in `DEFAULT_HASH_KEY_IPv4_ADDR` and `DEFAULT_HASH_KEY_L4_PORT`.

Dependencies/integration:
- `fman_init()` in `fman.c` calls `keygen_init(fman->kg_regs)`.
- Port-level hashing consumers are expected to call `keygen_port_hashing_init()` with HW port ID and FQID spread parameters.

Risks / code notes:
- `keygen_write_ar_wait()` busy-spins until GO clears and has no timeout, so a wedged KeyGen block can hang the caller indefinitely.
- `keygen_init()` clears all 64 port bindings and classification plans but ignores return values from `keygen_write_ar_wait()`.
- `keygen_port_hashing_init()` validates `hash_size` as power-of-two but does not enforce the comment requirement that `base_fqid` be aligned to `hash_size`.
- No locking is visible around scheme allocation or binding; concurrent callers could race scheme selection and programming.
- Only initialization and additive port hashing are visible; there is no teardown/unbind API in this subset.

Study notes:
- The critical programming flow is `keygen_port_hashing_init()` -> `keygen_scheme_setup()` -> `keygen_write_scheme()` -> `keygen_bind_port_to_schemes()`.
- The scheme model is intentionally limited: one scheme per port, hard-coded indirect enqueue behavior, no shared/multi-tenant scheme logic.
