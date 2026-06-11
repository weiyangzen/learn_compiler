# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-pko.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/cvmx-pko.c`
- Purpose: executive-layer bring-up and teardown for Octeon PKO (packet output) hardware, including queue/port programming, enable/disable, shutdown, and rate limiting.
- Important symbols: `cvmx_pko_initialize_global`, `cvmx_pko_enable`, `cvmx_pko_disable`, `cvmx_pko_shutdown`, `cvmx_pko_config_port`, `cvmx_pko_rate_limit_packets`, `cvmx_pko_rate_limit_bits`; CN68XX has a separate path via `__cvmx_pko_port_map_o68` and `__cvmx_pko_queue_alloc_o68`.
- Dependencies/config: heavy CSR access via `cvmx_{read,write}_csr`, command-queue APIs (`cvmx_cmd_queue_initialize/buffer/shutdown`), helper topology APIs (`cvmx_helper_*`), FPA pool constants, and model gating with `OCTEON_IS_MODEL`.
- Integration role: bridges logical ports/queues to PKO hardware tables and command buffers; older chips use `cvmx_pko_config_port`, CN68XX mostly short-circuits that public API because setup is centralized elsewhere.
- Risks: many hard-coded model-specific mappings and QoS masks; queue init failures abort partially; static-priority validation is strict and pass1 silicon rejects static-priority mode; rate-limit math divides by caller-supplied rates with no local zero checks.
- Study notes: follow the hardware table programming sequence (`*_PTRS`, `REG_FLAGS`, queue mode) and note that shutdown explicitly invalidates all queue entries before resetting PKO.
