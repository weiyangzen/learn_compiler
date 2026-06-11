# Research: sources/bpf-next/drivers/iio/dummy/iio_dummy_evgen.h

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dummy/iio_dummy_evgen.h`
Small ABI header shared with the dummy event consumer, declaring fake register payload `struct iio_dummy_regs { u32 reg_id; u32 reg_data; }` and the exported IRQ allocation/register access helpers. Its integration role is to formalize the fake event-generator contract without exposing implementation details.
