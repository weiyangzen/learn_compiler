# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port.h

Source group: `group-002555-ed0446b00080`
Grouped report: `Docs/researches/groups/group-002555-ed0446b00080_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlx5/core/en/port.h`
- Declares the port-register and FEC APIs used elsewhere in `en`. It also defines the driver’s FEC policy enum values, which are software-visible encodings passed into the PPLM helpers.
- Study note: this header is the narrow contract for port-level knobs; actual register packing and capability branching all live in `port.c`.
