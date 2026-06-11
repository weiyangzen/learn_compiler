# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pko.h

Source group: `group-000780-0acb72838e68`
Grouped report: `Docs/researches/groups/group-000780-0acb72838e68_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pko.h`
- Purpose: public PKO interface for packet transmission, queue mapping, locking policy, command formatting, and port status retrieval.
- Important symbols: constants like `CVMX_PKO_MAX_OUTPUT_QUEUES`, `CVMX_PKO_NUM_OUTPUT_PORTS`, `CVMX_PKO_ILLEGAL_QUEUE`; enums `cvmx_pko_status_t` and `cvmx_pko_lock_t`; `cvmx_pko_doorbell_address_t`; `union cvmx_pko_command_word0`; inline helpers `cvmx_pko_doorbell`, `cvmx_pko_send_packet_prepare`, `cvmx_pko_send_packet_finish`, `cvmx_pko_send_packet_finish3`, `cvmx_pko_get_base_queue*`, `cvmx_pko_get_port_status`.
- Dependencies/integration: includes `cvmx-fpa.h`, `cvmx-pow.h`, `cvmx-cmd-queue.h`, and `cvmx-pko-defs.h`; integrates PKO with POW atomic tags and the shared command queue subsystem rather than writing packet commands directly to hardware.
- Risks/study notes: atomic-tag locking preserves ordering but explicitly forbids deschedule and uses a fake WQE pointer; command-queue locking is portable but does not preserve ordering; base-queue math depends on external queue-count macros; the little-endian layout of `cvmx_pko_doorbell_address_t` does not mirror the big-endian `port` width, which is worth auditing if little-endian builds matter.
