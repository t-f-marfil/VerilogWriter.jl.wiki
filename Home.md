Welcome to the VerilogWriter.jl wiki!
## 0.4.0
+ Add Mid-level functionalities
+ Interpolation of objects inside converter macro is available
    + Converter functions are removed instead

## 0.3.3
+ Bug fix in width inference, stronger inference implemented
+ `Vmodule` object can now be created with `vpush!`
+ support for 2d reg (e.g. `reg [10:0] ram [1023:0]`)

## 0.3.2
+ Bug fix in parsers
  + `a+b+c` and `p*q*r*...` parsed wrong in previous implementations
+ Introduced macros for constructing FSM
+ Add indexed part select
+ Add module instantiation

## 0.3.1
+ Add automatic reset of always blocks
+ Add wire width inference

## 0.3.0
+ Add Finite State Machines and the handlers
+ Add case statements

## 0.2.2

+ More flexible interpolations in converter functions
+ Add various unit tests
+ Wireexpr literals with bit width specification (available only from constructors)

## 0.2.1

+ Generated objects can now be interpolated back into Verilog-like codes
+ Reduction Operator (`&, |, ^`), conditional operators (`&&, ||`), some of which are not Julia operators, are available inside quotation 

## 0.2.0

+ Add more Verilog operators 
+ Slice, bitselect now available
+ Output Verilog (`always` and `always @*`)

## 0.1.0
Initial version. 

+ Verilog/SystemVerilog operators, syntaxes are poorly supported yet (even slice in wires). 
+ Output format is of SystemVerilog, not Verilog.
+ No useful handlers for generated structs yet.

