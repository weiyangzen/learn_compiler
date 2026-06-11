# Research: sources/bpf-next/include/uapi/linux/virtio_gpio.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_gpio.h`
- Purpose: virtio GPIO command/config ABI, including optional IRQ support.
- Important symbols: feature bit `VIRTIO_GPIO_F_IRQ`; request types `VIRTIO_GPIO_MSG_*`; direction and IRQ-type enums encoded as macros; config `virtio_gpio_config`; request/response structs for normal GPIO ops and IRQ ops.
- Dependencies/integration: depends on `linux/types.h`; this header defines message payload layouts for virtqueue exchange.
- Risks/study notes: response structs are very small and status-driven, so transport code must not assume richer payloads; `GET_NAMES` returns a flexible array, requiring caller-side buffer sizing from `gpio_names_size`.
