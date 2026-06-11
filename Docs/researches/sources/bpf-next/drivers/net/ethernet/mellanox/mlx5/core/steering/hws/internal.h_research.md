# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/internal.h

Source group: `group-002572-c66b38d2de03`
Grouped report: `Docs/researches/groups/group-002572-c66b38d2de03_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/internal.h`
- Purpose: umbrella internal header for the HWS implementation.
- Important symbols/config: includes most subsystem headers (`context`, `table`, `action`, `definer`, `matcher`, `rule`, `bwc`, etc.), defines common size constants, `IS_BIT_SET`, logging wrappers (`mlx5hws_err/info/dbg`), and `MLX5HWS_TABLE_TYPE_BASE`.
- Dependencies/integration: nearly every `.c` file in this subset includes it to get subsystem visibility and shared helpers.
- Risks/study notes: `is_mem_zero()` treats zero-length input as a warning-worthy special case; local `align()` is a generic bit-mask align helper, so name collisions with other align helpers are something to watch when reading adjacent code.
