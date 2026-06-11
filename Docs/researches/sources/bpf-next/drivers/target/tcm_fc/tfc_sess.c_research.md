# Research: sources/bpf-next/drivers/target/tcm_fc/tfc_sess.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/target/tcm_fc/tfc_sess.c`
- Purpose: manages FC target sessions (`ft_sess`) keyed by remote port ID, plus PRLI/PRLO interaction with libfc.
- Important symbols/config: `ft_tport_get()` creates/binds per-lport `ft_tport`; `ft_sess_get()` performs RCU hash lookup with kref acquisition; `ft_sess_create()` allocates target-core sessions; `ft_prli()` / `ft_prlo()` are libfc provider hooks; `ft_recv()` resolves the session and forwards frames to `ft_recv_req()`.
- Dependencies: relies on libfc remote-port callbacks, RCU + kref lifetime management, and target core session setup/teardown.
- Integration role: translates FC image-pair establishment into target-core session objects and keeps per-lport session hashes synchronized with fabric events.
- Risks: the code mixes mutex, RCU, and kref patterns; session teardown must avoid use-after-free across concurrent frame receive. `port_id` is set to `-1` on unhash, so callers must tolerate logically-dead sessions until refs drain.
- Study notes: PRLI is the important protocol entry: it decides whether the target role is enabled and whether a session is created. Follow `ft_sess_create()` into `target_setup_session()` to understand how transport-facing commands get preallocated.
