# Research: sources/bpf-next/drivers/net/fddi/skfp/h/mbuf.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/mbuf.h`
- Purpose/integration: small SMT-local buffer abstraction used for management frames and internal queues.
- Important symbols/deps: `struct s_mbuf`/`SMbuf` contain `sm_next`, `sm_off`, `sm_len`, and fixed `sm_data[M_SIZE]`; `smtod()`/`smtodoff()` provide typed access into payload storage; aliases map to “standard mbuf” names when `NO_STD_MBUF` is unset.
- Risks/study notes: storage is fixed-size and small (`MAX_MBUF` default 4), so code often assumes low concurrency for SMT traffic; `sm_off` is caller-managed, so parsing/building relies on correct alignment and offset discipline.
