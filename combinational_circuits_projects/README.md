Half Adder Design Using Verilog HDL

Project Overview

This project focuses on the design and simulation of a Half Adder using Verilog HDL.

A Half Adder is a basic combinational logic circuit that performs the addition of two single-bit binary inputs. It produces two outputs: Sum and Carry.

I developed this project to gain practical experience in RTL design and understand how digital logic concepts can be implemented and verified using Verilog.

Design Specifications

- Circuit Type: Combinational Logic
- Inputs: A, B
- Outputs: Sum, Carry
- HDL: Verilog

Logic Expressions

The Half Adder is implemented using the following Boolean expressions:

- Sum = A XOR B
- Carry = A AND B

Truth Table

A| B| Sum| Carry
0| 0| 0| 0
0| 1| 1| 0
1| 0| 1| 0
1| 1| 0| 1

Design and Verification

The circuit was described using Verilog HDL. A separate testbench was written to verify the design by applying all four possible input combinations.

The simulation was performed using EDA Playground, and the output waveforms were observed using EPWave.

The simulated results matched the expected truth table.

Tools Used

- Verilog HDL
- EDA Playground
- EPWave

Repository Structure

- "half_adder.v" 
- "half_adder_tb.v" 
- "waveform.png" 
- README.md

Key Learning Outcomes

Through this project, I gained practical experience in:

- Writing a basic RTL design using Verilog.
- Understanding the use of XOR and AND logic gates.
- Developing a testbench for functional verification.
- Applying input combinations and analysing simulation waveforms.

Conclusion

The Half Adder was successfully designed and simulated. This project gave me a practical starting point in Verilog HDL and strengthened my understanding of combinational circuit design.

It is the first project in my journey towards learning RTL design and VLSI engineering.