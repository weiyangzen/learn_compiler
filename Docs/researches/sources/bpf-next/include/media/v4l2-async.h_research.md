# Research: sources/bpf-next/include/media/v4l2-async.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/v4l2-async.h`
Purpose: asynchronous V4L2 subdevice matching/registration API. It defines match descriptors, async connection/notifier structures, notifier callbacks, helper allocators for fwnode/I2C matches, endpoint list support, and register/unregister/cleanup functions.  
Dependencies/integration: central to bridge-sensor discovery via fwnodes or legacy I2C topology, and interacts with `v4l2_device`/`v4l2_subdev`. Risk/study note: driver-specific async structs must embed `v4l2_async_connection` first, making layout a hard contract.
