# Research: sources/gcc/gcc/common/config/pru/pru-common.cc

**Purpose**  
Defines TI PRU shared default target flags, unwind model, and optimization defaults.

**Important APIs/Data Structures**  
`TARGET_DEFAULT_TARGET_FLAGS` enables loop, multiply, and fill-zero optimizations by default. `TARGET_EXCEPT_UNWIND_INFO` forces SJLJ unwinding. `pru_option_optimization_table[]` enables section anchors at `-O1+`.

**Control Flow**  
There are no functions. GCC consumes the macro-provided defaults and static optimization table when constructing the common hook object.

**Dependencies**  
Relies on common-target infrastructure and PRU-specific option masks from the target headers.

**Integration Points**  
Shapes default PRU code generation through option defaults and feeds unwind policy into generic exception-handling configuration.

**Risks**  
Default optimization masks directly affect generated instruction sequences, so unexpected backend interactions can surface even though the file itself is declarative.

**Test/Build Signals**  
Signals come from PRU target builds, `-O1+` codegen using section anchors, and exception-model tests observing SJLJ behavior.
