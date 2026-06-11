# Research: sources/bpf-next/sound/soc/renesas/rcar/cmd.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/cmd.c`
- Purpose: CMD module wrapper for SCU routing between SRC/CTU/MIX/DVC and downstream busif/clock selection; mainly a route-programming and start/stop shim.
- Important symbols/config: `rsnd_cmd_init()` computes `CMD_ROUTE_SLCT` from source IDs, mixer fan-in, and `cmd_case[]`; also programs `CMD_BUSIF_MODE`, `CMD_BUSIF_DALIGN`, and ADG timing via `rsnd_adg_set_cmd_timsel_gen2()`. `rsnd_cmd_probe()` sizes CMD count from `priv->dvc_nr`, effectively coupling CMD presence to DVC instances.
- Dependencies/integration/risks: depends on DVC/MIX/SRC graph discovered in `core.c`, and on ADG timing setup. Risk is largely topology correctness: comments explicitly say impossible routing is not validated, so DT/integrator mistakes can produce bad hardware routes without early rejection.
