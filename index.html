import React, { useMemo, useState } from "react";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Progress } from "@/components/ui/progress";
import { Badge } from "@/components/ui/badge";
import { Accordion, AccordionContent, AccordionItem, AccordionTrigger } from "@/components/ui/accordion";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "@/components/ui/select";
import { motion } from "framer-motion";
import { Zap, Calculator, CircuitBoard, ShieldCheck, BookOpen, Gauge, Brain } from "lucide-react";

const fundamentals = [
  {
    id: "quantities",
    title: "Electrical Quantities",
    icon: Gauge,
    summary: "Learn the language of electricity: voltage, current, resistance, power, charge, and energy.",
    bullets: [
      "Voltage (V): electrical potential difference, the push that drives charge.",
      "Current (I): rate of flow of charge, measured in amperes.",
      "Resistance (R): opposition to current flow, measured in ohms.",
      "Power (P): rate of energy transfer, measured in watts.",
      "Energy (E): power over time, commonly expressed in joules or watt-hours.",
      "Charge (Q): measured in coulombs; current is charge moving over time."
    ],
    learn: [
      "How the four main quantities relate to each other.",
      "Units and symbols used in electrical problems.",
      "The difference between power and energy.",
      "Why engineers track both magnitude and direction."
    ]
  },
  {
    id: "ohms-law",
    title: "Ohm's Law",
    icon: Zap,
    summary: "The first law you should be able to use instantly: V = I × R.",
    bullets: [
      "V = I × R",
      "I = V / R",
      "R = V / I",
      "Predict how changing one variable affects the others.",
      "Use dimensional awareness: volts, amps, ohms."
    ],
    learn: [
      "Solve for any unknown when two values are known.",
      "Understand proportional relationships, not just formulas.",
      "Interpret physical meaning: more resistance means less current for the same voltage."
    ]
  },
  {
    id: "power",
    title: "Power Relationships",
    icon: Calculator,
    summary: "Power tells you how much electrical work is being done or lost as heat.",
    bullets: [
      "P = V × I",
      "P = I²R",
      "P = V² / R",
      "Power ratings matter for wires, loads, and safety.",
      "Higher current often means higher heating losses."
    ],
    learn: [
      "Choose the right power formula based on what you know.",
      "Understand why resistors and wires heat up.",
      "Estimate whether a component is operating safely."
    ]
  },
  {
    id: "series-parallel",
    title: "Series and Parallel Circuits",
    icon: CircuitBoard,
    summary: "This is where circuits stop looking abstract and start behaving predictably.",
    bullets: [
      "Series: same current through every element.",
      "Parallel: same voltage across every branch.",
      "Series resistances add directly.",
      "Parallel resistances reduce overall equivalent resistance.",
      "Current division and voltage division are core tools."
    ],
    learn: [
      "Identify whether elements are in series or parallel.",
      "Compute equivalent resistance.",
      "Predict what happens to total current and voltage distribution."
    ]
  },
  {
    id: "kirchhoff",
    title: "Kirchhoff's Laws",
    icon: Brain,
    summary: "These laws let you reason through real circuits that are too complex for shortcuts.",
    bullets: [
      "KCL: total current entering a node equals total current leaving it.",
      "KVL: total voltage rise and drop around a closed loop sums to zero.",
      "Nodes, branches, and loops are the vocabulary of circuit analysis.",
      "These laws are the backbone of troubleshooting."
    ],
    learn: [
      "Apply KCL at junctions.",
      "Apply KVL around loops.",
      "Set up equations for unknown currents and voltages."
    ]
  },
  {
    id: "acdc",
    title: "AC vs DC",
    icon: Zap,
    summary: "You need a clean mental model for the two major types of electrical behavior.",
    bullets: [
      "DC flows in one direction with fixed polarity.",
      "AC changes direction periodically.",
      "Frequency is measured in hertz.",
      "RMS values are used for AC measurements.",
      "Batteries supply DC; many power systems distribute AC."
    ],
    learn: [
      "The meaning of waveform, frequency, amplitude, and polarity.",
      "Why AC is useful for transmission and motors.",
      "Why DC is common in electronics and battery systems."
    ]
  },
  {
    id: "components",
    title: "Basic Components",
    icon: CircuitBoard,
    summary: "Recognize the parts, what they do, and what behavior they introduce into a circuit.",
    bullets: [
      "Resistor: limits current, creates voltage drops.",
      "Capacitor: stores energy in an electric field.",
      "Inductor: stores energy in a magnetic field.",
      "Diode: allows current primarily in one direction.",
      "Fuse and breaker: protect against overcurrent.",
      "Switch: opens or closes a circuit path."
    ],
    learn: [
      "Basic function and symbol of each component.",
      "How component choice changes circuit behavior.",
      "Where each component appears in practical systems."
    ]
  },
  {
    id: "measurement",
    title: "Measurement and Multimeter Use",
    icon: Gauge,
    summary: "If you can measure correctly, you can troubleshoot correctly.",
    bullets: [
      "Measure voltage in parallel.",
      "Measure current in series.",
      "Measure resistance only on de-energized circuits.",
      "Use continuity mode to check for complete paths.",
      "Always verify meter settings before probing."
    ],
    learn: [
      "Which meter mode matches which test.",
      "How wrong meter placement can create dangerous mistakes.",
      "How to isolate a fault instead of guessing."
    ]
  },
  {
    id: "safety",
    title: "Electrical Safety",
    icon: ShieldCheck,
    summary: "Safety is not a side topic. It is part of the fundamentals.",
    bullets: [
      "De-energize when possible before working.",
      "Lockout/tagout prevents accidental re-energizing.",
      "Use proper PPE and insulated tools when required.",
      "Respect stored energy in capacitors and rotating equipment.",
      "Grounding and bonding reduce shock hazards."
    ],
    learn: [
      "The purpose of LOTO.",
      "Basic shock and arc hazard awareness.",
      "Why assumptions kill: always verify zero energy state."
    ]
  }
];

const quizBank = [
  {
    question: "A 12 V source is connected across a 4 Ω resistor. What is the current?",
    options: ["48 A", "3 A", "0.33 A", "16 A"],
    answer: "3 A",
    explanation: "Use Ohm's law: I = V / R = 12 / 4 = 3 A."
  },
  {
    question: "In a series circuit, which quantity stays the same through each component?",
    options: ["Voltage", "Current", "Resistance", "Power"],
    answer: "Current",
    explanation: "In a series circuit, the same current flows through every element."
  },
  {
    question: "Which formula is valid for electrical power?",
    options: ["P = V / I", "P = I / R", "P = V × I", "P = R / V"],
    answer: "P = V × I",
    explanation: "Electrical power is the product of voltage and current."
  },
  {
    question: "In a parallel circuit, which quantity is the same across each branch?",
    options: ["Current", "Power", "Voltage", "Resistance"],
    answer: "Voltage",
    explanation: "All branches in parallel share the same voltage."
  },
  {
    question: "What should you do before measuring resistance with a multimeter?",
    options: ["Increase supply voltage", "Energize the circuit", "De-energize the circuit", "Switch meter to current mode"],
    answer: "De-energize the circuit",
    explanation: "Resistance is measured on de-energized circuits to avoid damage and false readings."
  }
];

function safeNum(value) {
  const n = Number(value);
  return Number.isFinite(n) ? n : 0;
}

function solveOhmsLaw(mode, a, b) {
  const x = safeNum(a);
  const y = safeNum(b);
  if (mode === "voltage") return x * y;
  if (mode === "current") return y === 0 ? null : x / y;
  if (mode === "resistance") return y === 0 ? null : x / y;
  return null;
}

function solvePower(mode, a, b) {
  const x = safeNum(a);
  const y = safeNum(b);
  if (mode === "vi") return x * y;
  if (mode === "i2r") return x * x * y;
  if (mode === "v2r") return y === 0 ? null : (x * x) / y;
  return null;
}

function equivalentResistance(mode, values) {
  const nums = values.map((v) => safeNum(v)).filter((v) => v > 0);
  if (!nums.length) return 0;
  if (mode === "series") return nums.reduce((a, b) => a + b, 0);
  const reciprocal = nums.reduce((a, b) => a + 1 / b, 0);
  return reciprocal === 0 ? null : 1 / reciprocal;
}

function StepCard({ number, title, children }) {
  return (
    <Card className="rounded-2xl shadow-sm border-slate-200">
      <CardHeader>
        <CardTitle className="text-lg flex items-center gap-3">
          <span className="flex h-8 w-8 items-center justify-center rounded-full bg-slate-900 text-white text-sm">{number}</span>
          {title}
        </CardTitle>
      </CardHeader>
      <CardContent className="text-sm text-slate-700 leading-6">{children}</CardContent>
    </Card>
  );
}

export default function EMFundamentalsInteractiveStudyApp() {
  const [activeTopic, setActiveTopic] = useState("quantities");

  const [ohmMode, setOhmMode] = useState("current");
  const [ohmA, setOhmA] = useState("12");
  const [ohmB, setOhmB] = useState("4");

  const [powerMode, setPowerMode] = useState("vi");
  const [powerA, setPowerA] = useState("12");
  const [powerB, setPowerB] = useState("3");

  const [circuitMode, setCircuitMode] = useState("series");
  const [resistors, setResistors] = useState(["10", "20", "30"]);
  const [supplyVoltage, setSupplyVoltage] = useState("12");

  const [quizIndex, setQuizIndex] = useState(0);
  const [selected, setSelected] = useState("");
  const [score, setScore] = useState(0);
  const [checked, setChecked] = useState(false);

  const active = fundamentals.find((t) => t.id === activeTopic);

  const ohmResult = useMemo(() => solveOhmsLaw(ohmMode, ohmA, ohmB), [ohmMode, ohmA, ohmB]);
  const powerResult = useMemo(() => solvePower(powerMode, powerA, powerB), [powerMode, powerA, powerB]);
  const req = useMemo(() => equivalentResistance(circuitMode, resistors), [circuitMode, resistors]);
  const totalCurrent = useMemo(() => {
    const v = safeNum(supplyVoltage);
    return req && req !== 0 ? v / req : 0;
  }, [supplyVoltage, req]);

  const quiz = quizBank[quizIndex];
  const progress = ((quizIndex) / quizBank.length) * 100;

  const submitAnswer = () => {
    if (checked) return;
    setChecked(true);
    if (selected === quiz.answer) setScore((s) => s + 1);
  };

  const nextQuestion = () => {
    if (quizIndex < quizBank.length - 1) {
      setQuizIndex((i) => i + 1);
      setSelected("");
      setChecked(false);
    }
  };

  return (
    <div className="min-h-screen bg-slate-50 text-slate-900">
      <div className="max-w-7xl mx-auto p-6 md:p-10">
        <motion.div
          initial={{ opacity: 0, y: 16 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.4 }}
          className="mb-8"
        >
          <div className="inline-flex items-center gap-2 rounded-full border border-slate-200 bg-white px-4 py-2 text-sm shadow-sm">
            <Zap className="h-4 w-4" />
            EM / EE Fundamentals Study App
          </div>
          <h1 className="text-4xl md:text-5xl font-semibold tracking-tight mt-4">Electrical fundamentals, organized and interactive</h1>
          <p className="text-slate-600 mt-4 max-w-3xl text-base md:text-lg leading-7">
            Built for your EM path and long-term Electrical Engineering foundation. Learn the concepts, solve the math, and practice troubleshooting logic in one place.
          </p>
        </motion.div>

        <Tabs defaultValue="learn" className="space-y-6">
          <TabsList className="grid grid-cols-1 md:grid-cols-4 gap-2 h-auto bg-transparent p-0">
            <TabsTrigger value="learn" className="rounded-2xl border bg-white shadow-sm py-3">Learn</TabsTrigger>
            <TabsTrigger value="calculators" className="rounded-2xl border bg-white shadow-sm py-3">Calculators</TabsTrigger>
            <TabsTrigger value="workflow" className="rounded-2xl border bg-white shadow-sm py-3">Problem Solving</TabsTrigger>
            <TabsTrigger value="quiz" className="rounded-2xl border bg-white shadow-sm py-3">Quiz</TabsTrigger>
          </TabsList>

          <TabsContent value="learn">
            <div className="grid lg:grid-cols-[280px_1fr] gap-6">
              <Card className="rounded-2xl shadow-sm border-slate-200 h-fit">
                <CardHeader>
                  <CardTitle className="text-lg">Core topics</CardTitle>
                </CardHeader>
                <CardContent className="space-y-2">
                  {fundamentals.map((topic) => {
                    const Icon = topic.icon;
                    const isActive = topic.id === activeTopic;
                    return (
                      <button
                        key={topic.id}
                        onClick={() => setActiveTopic(topic.id)}
                        className={`w-full text-left rounded-2xl border p-3 transition ${isActive ? "bg-slate-900 text-white border-slate-900" : "bg-white hover:bg-slate-100 border-slate-200"}`}
                      >
                        <div className="flex items-center gap-3">
                          <Icon className="h-4 w-4" />
                          <span className="font-medium text-sm">{topic.title}</span>
                        </div>
                      </button>
                    );
                  })}
                </CardContent>
              </Card>

              <motion.div initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }} key={activeTopic}>
                <Card className="rounded-2xl shadow-sm border-slate-200">
                  <CardHeader>
                    <div className="flex items-center gap-3 flex-wrap">
                      <Badge variant="secondary" className="rounded-full px-3 py-1">Fundamental</Badge>
                      <CardTitle className="text-2xl">{active?.title}</CardTitle>
                    </div>
                    <p className="text-slate-600 text-base leading-7">{active?.summary}</p>
                  </CardHeader>
                  <CardContent className="grid md:grid-cols-2 gap-6">
                    <div>
                      <h3 className="font-semibold mb-3">What you should know</h3>
                      <ul className="space-y-3 text-sm text-slate-700 leading-6 list-disc pl-5">
                        {active?.bullets.map((item) => <li key={item}>{item}</li>)}
                      </ul>
                    </div>
                    <div>
                      <h3 className="font-semibold mb-3">What mastery looks like</h3>
                      <ul className="space-y-3 text-sm text-slate-700 leading-6 list-disc pl-5">
                        {active?.learn.map((item) => <li key={item}>{item}</li>)}
                      </ul>
                    </div>
                  </CardContent>
                </Card>

                <div className="grid md:grid-cols-2 xl:grid-cols-3 gap-6 mt-6">
                  <Card className="rounded-2xl shadow-sm border-slate-200">
                    <CardHeader>
                      <CardTitle className="text-lg">Formula pack</CardTitle>
                    </CardHeader>
                    <CardContent className="text-sm text-slate-700 space-y-2">
                      <div><strong>Ohm's law:</strong> V = IR, I = V/R, R = V/I</div>
                      <div><strong>Power:</strong> P = VI, P = I²R, P = V²/R</div>
                      <div><strong>Charge:</strong> Q = It</div>
                      <div><strong>Energy:</strong> E = Pt</div>
                      <div><strong>Parallel resistors:</strong> 1/Req = 1/R1 + 1/R2 + ...</div>
                    </CardContent>
                  </Card>
                  <Card className="rounded-2xl shadow-sm border-slate-200">
                    <CardHeader>
                      <CardTitle className="text-lg">Mental models</CardTitle>
                    </CardHeader>
                    <CardContent className="text-sm text-slate-700 space-y-2 leading-6">
                      <div>Voltage is the push.</div>
                      <div>Current is the flow.</div>
                      <div>Resistance restricts the flow.</div>
                      <div>Power tells you how intense the energy transfer is.</div>
                      <div>Troubleshooting is following where voltage or current stops behaving correctly.</div>
                    </CardContent>
                  </Card>
                  <Card className="rounded-2xl shadow-sm border-slate-200">
                    <CardHeader>
                      <CardTitle className="text-lg">Study priorities</CardTitle>
                    </CardHeader>
                    <CardContent className="text-sm text-slate-700 space-y-2 leading-6">
                      <div>1. Learn units and formulas.</div>
                      <div>2. Solve simple DC problems.</div>
                      <div>3. Identify series vs parallel instantly.</div>
                      <div>4. Use meter logic correctly.</div>
                      <div>5. Build safe troubleshooting habits.</div>
                    </CardContent>
                  </Card>
                </div>
              </motion.div>
            </div>
          </TabsContent>

          <TabsContent value="calculators">
            <div className="grid xl:grid-cols-3 gap-6">
              <Card className="rounded-2xl shadow-sm border-slate-200">
                <CardHeader>
                  <CardTitle>Ohm's Law Solver</CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <Select value={ohmMode} onValueChange={setOhmMode}>
                    <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                    <SelectContent>
                      <SelectItem value="current">Solve current (I = V / R)</SelectItem>
                      <SelectItem value="voltage">Solve voltage (V = I × R)</SelectItem>
                      <SelectItem value="resistance">Solve resistance (R = V / I)</SelectItem>
                    </SelectContent>
                  </Select>

                  {ohmMode === "current" && (
                    <>
                      <Input value={ohmA} onChange={(e) => setOhmA(e.target.value)} placeholder="Voltage (V)" className="rounded-xl" />
                      <Input value={ohmB} onChange={(e) => setOhmB(e.target.value)} placeholder="Resistance (Ω)" className="rounded-xl" />
                    </>
                  )}
                  {ohmMode === "voltage" && (
                    <>
                      <Input value={ohmA} onChange={(e) => setOhmA(e.target.value)} placeholder="Current (A)" className="rounded-xl" />
                      <Input value={ohmB} onChange={(e) => setOhmB(e.target.value)} placeholder="Resistance (Ω)" className="rounded-xl" />
                    </>
                  )}
                  {ohmMode === "resistance" && (
                    <>
                      <Input value={ohmA} onChange={(e) => setOhmA(e.target.value)} placeholder="Voltage (V)" className="rounded-xl" />
                      <Input value={ohmB} onChange={(e) => setOhmB(e.target.value)} placeholder="Current (A)" className="rounded-xl" />
                    </>
                  )}

                  <div className="rounded-2xl bg-slate-100 p-4 text-sm">
                    <div className="text-slate-500">Result</div>
                    <div className="text-2xl font-semibold mt-1">
                      {ohmResult === null ? "Undefined" : `${ohmResult.toFixed(3)}`}
                      {ohmMode === "current" && " A"}
                      {ohmMode === "voltage" && " V"}
                      {ohmMode === "resistance" && " Ω"}
                    </div>
                  </div>
                </CardContent>
              </Card>

              <Card className="rounded-2xl shadow-sm border-slate-200">
                <CardHeader>
                  <CardTitle>Power Solver</CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <Select value={powerMode} onValueChange={setPowerMode}>
                    <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                    <SelectContent>
                      <SelectItem value="vi">Solve power with P = VI</SelectItem>
                      <SelectItem value="i2r">Solve power with P = I²R</SelectItem>
                      <SelectItem value="v2r">Solve power with P = V²/R</SelectItem>
                    </SelectContent>
                  </Select>

                  {powerMode === "vi" && (
                    <>
                      <Input value={powerA} onChange={(e) => setPowerA(e.target.value)} placeholder="Voltage (V)" className="rounded-xl" />
                      <Input value={powerB} onChange={(e) => setPowerB(e.target.value)} placeholder="Current (A)" className="rounded-xl" />
                    </>
                  )}
                  {powerMode === "i2r" && (
                    <>
                      <Input value={powerA} onChange={(e) => setPowerA(e.target.value)} placeholder="Current (A)" className="rounded-xl" />
                      <Input value={powerB} onChange={(e) => setPowerB(e.target.value)} placeholder="Resistance (Ω)" className="rounded-xl" />
                    </>
                  )}
                  {powerMode === "v2r" && (
                    <>
                      <Input value={powerA} onChange={(e) => setPowerA(e.target.value)} placeholder="Voltage (V)" className="rounded-xl" />
                      <Input value={powerB} onChange={(e) => setPowerB(e.target.value)} placeholder="Resistance (Ω)" className="rounded-xl" />
                    </>
                  )}

                  <div className="rounded-2xl bg-slate-100 p-4 text-sm">
                    <div className="text-slate-500">Result</div>
                    <div className="text-2xl font-semibold mt-1">{powerResult === null ? "Undefined" : `${powerResult.toFixed(3)} W`}</div>
                  </div>
                </CardContent>
              </Card>

              <Card className="rounded-2xl shadow-sm border-slate-200">
                <CardHeader>
                  <CardTitle>Equivalent Resistance + Circuit Summary</CardTitle>
                </CardHeader>
                <CardContent className="space-y-4">
                  <Select value={circuitMode} onValueChange={setCircuitMode}>
                    <SelectTrigger className="rounded-xl"><SelectValue /></SelectTrigger>
                    <SelectContent>
                      <SelectItem value="series">Series</SelectItem>
                      <SelectItem value="parallel">Parallel</SelectItem>
                    </SelectContent>
                  </Select>

                  <div className="grid grid-cols-3 gap-2">
                    {resistors.map((r, i) => (
                      <Input
                        key={i}
                        value={r}
                        onChange={(e) => setResistors((prev) => prev.map((item, idx) => idx === i ? e.target.value : item))}
                        placeholder={`R${i + 1}`}
                        className="rounded-xl"
                      />
                    ))}
                  </div>
                  <Button variant="outline" className="rounded-xl" onClick={() => setResistors((prev) => [...prev, ""])}>Add resistor</Button>
                  <Input value={supplyVoltage} onChange={(e) => setSupplyVoltage(e.target.value)} placeholder="Supply voltage (V)" className="rounded-xl" />

                  <div className="rounded-2xl bg-slate-100 p-4 text-sm space-y-2">
                    <div><span className="text-slate-500">Equivalent resistance:</span> <strong>{req ? `${req.toFixed(3)} Ω` : "0 Ω"}</strong></div>
                    <div><span className="text-slate-500">Total current:</span> <strong>{Number.isFinite(totalCurrent) ? `${totalCurrent.toFixed(3)} A` : "Undefined"}</strong></div>
                    <div className="text-slate-600 leading-6">
                      {circuitMode === "series"
                        ? "Series rule: current stays the same through each resistor, and voltage divides across them."
                        : "Parallel rule: voltage stays the same across each branch, and current splits across the branches."}
                    </div>
                  </div>
                </CardContent>
              </Card>
            </div>
          </TabsContent>

          <TabsContent value="workflow">
            <div className="grid xl:grid-cols-2 gap-6">
              <div className="space-y-6">
                <StepCard number="1" title="Read the problem carefully">
                  Identify what is given, what is unknown, and what kind of circuit you are looking at. Write down units immediately.
                </StepCard>
                <StepCard number="2" title="Sketch the circuit or describe it in plain language">
                  Mark the source, components, nodes, and any current paths. Even a rough drawing makes mistakes easier to catch.
                </StepCard>
                <StepCard number="3" title="Choose the right principle">
                  Use Ohm's law for single relationships, series/parallel rules for simplification, and Kirchhoff's laws for more complex loops and nodes.
                </StepCard>
                <StepCard number="4" title="Solve one step at a time">
                  Compute equivalent resistance first when possible, then total current, then branch values, then power. Do not jump randomly between formulas.
                </StepCard>
                <StepCard number="5" title="Check if the answer makes physical sense">
                  A tiny resistor with a large voltage should produce high current. Total branch current in parallel should add up to source current. Units must match.
                </StepCard>
              </div>

              <Card className="rounded-2xl shadow-sm border-slate-200">
                <CardHeader>
                  <CardTitle>Troubleshooting logic</CardTitle>
                </CardHeader>
                <CardContent>
                  <Accordion type="single" collapsible className="w-full">
                    <AccordionItem value="item-1">
                      <AccordionTrigger>No voltage where it should exist</AccordionTrigger>
                      <AccordionContent className="text-sm text-slate-700 leading-6">
                        Start at the source and move forward. Check supply voltage, protection devices, switches, connectors, and continuity of the path.
                      </AccordionContent>
                    </AccordionItem>
                    <AccordionItem value="item-2">
                      <AccordionTrigger>Current is too high</AccordionTrigger>
                      <AccordionContent className="text-sm text-slate-700 leading-6">
                        Suspect low resistance, a short path, an incorrectly connected load, or a failed component drawing more current than normal.
                      </AccordionContent>
                    </AccordionItem>
                    <AccordionItem value="item-3">
                      <AccordionTrigger>Component is overheating</AccordionTrigger>
                      <AccordionContent className="text-sm text-slate-700 leading-6">
                        Check power dissipation. A resistor may be dissipating more power than its rating, or current may be higher than expected.
                      </AccordionContent>
                    </AccordionItem>
                    <AccordionItem value="item-4">
                      <AccordionTrigger>Meter readings make no sense</AccordionTrigger>
                      <AccordionContent className="text-sm text-slate-700 leading-6">
                        Recheck the meter mode, probe placement, AC/DC selection, circuit state, and whether you are measuring in series or parallel correctly.
                      </AccordionContent>
                    </AccordionItem>
                    <AccordionItem value="item-5">
                      <AccordionTrigger>Safety before diagnosis</AccordionTrigger>
                      <AccordionContent className="text-sm text-slate-700 leading-6">
                        De-energize whenever possible, verify zero energy state, and use lockout/tagout procedures when required. Never troubleshoot by gambling.
                      </AccordionContent>
                    </AccordionItem>
                  </Accordion>
                </CardContent>
              </Card>
            </div>
          </TabsContent>

          <TabsContent value="quiz">
            <div className="grid xl:grid-cols-[1fr_320px] gap-6">
              <Card className="rounded-2xl shadow-sm border-slate-200">
                <CardHeader>
                  <div className="flex items-center justify-between gap-4">
                    <CardTitle>Practice quiz</CardTitle>
                    <Badge className="rounded-full">Question {quizIndex + 1} / {quizBank.length}</Badge>
                  </div>
                  <Progress value={progress} className="mt-2" />
                </CardHeader>
                <CardContent className="space-y-6">
                  <div className="text-lg font-medium leading-7">{quiz.question}</div>
                  <div className="grid gap-3">
                    {quiz.options.map((opt) => {
                      const isCorrect = checked && opt === quiz.answer;
                      const isWrong = checked && opt === selected && selected !== quiz.answer;
                      return (
                        <button
                          key={opt}
                          onClick={() => !checked && setSelected(opt)}
                          className={`rounded-2xl border p-4 text-left transition ${selected === opt ? "border-slate-900 bg-slate-100" : "border-slate-200 bg-white hover:bg-slate-50"} ${isCorrect ? "border-emerald-500 bg-emerald-50" : ""} ${isWrong ? "border-red-500 bg-red-50" : ""}`}
                        >
                          {opt}
                        </button>
                      );
                    })}
                  </div>
                  <div className="flex flex-wrap gap-3">
                    <Button onClick={submitAnswer} className="rounded-xl" disabled={!selected || checked}>Check answer</Button>
                    <Button onClick={nextQuestion} variant="outline" className="rounded-xl" disabled={!checked || quizIndex === quizBank.length - 1}>Next</Button>
                  </div>
                  {checked && (
                    <div className="rounded-2xl bg-slate-100 p-4 text-sm text-slate-700 leading-6">
                      <strong>{selected === quiz.answer ? "Correct." : "Not quite."}</strong> {quiz.explanation}
                    </div>
                  )}
                </CardContent>
              </Card>

              <Card className="rounded-2xl shadow-sm border-slate-200 h-fit">
                <CardHeader>
                  <CardTitle>Your results</CardTitle>
                </CardHeader>
                <CardContent className="space-y-3 text-sm text-slate-700">
                  <div className="rounded-2xl bg-slate-100 p-4">
                    <div className="text-slate-500">Score</div>
                    <div className="text-3xl font-semibold mt-1">{score} / {quizBank.length}</div>
                  </div>
                  <div className="leading-6">
                    Use the quiz to check whether the formulas and circuit rules are becoming automatic. Your goal is not just correct answers, but fast and confident reasoning.
                  </div>
                  {quizIndex === quizBank.length - 1 && checked && (
                    <Button
                      className="rounded-xl w-full"
                      onClick={() => {
                        setQuizIndex(0);
                        setSelected("");
                        setChecked(false);
                        setScore(0);
                      }}
                    >
                      Restart quiz
                    </Button>
                  )}
                </CardContent>
              </Card>
            </div>
          </TabsContent>
        </Tabs>

        <div className="grid md:grid-cols-3 gap-6 mt-10">
          <Card className="rounded-2xl shadow-sm border-slate-200">
            <CardHeader><CardTitle className="text-lg flex items-center gap-2"><BookOpen className="h-4 w-4" /> What to study first</CardTitle></CardHeader>
            <CardContent className="text-sm text-slate-700 leading-6">
              Start with electrical quantities, Ohm's law, and power. Then move to series/parallel circuits, measurement, and safety.
            </CardContent>
          </Card>
          <Card className="rounded-2xl shadow-sm border-slate-200">
            <CardHeader><CardTitle className="text-lg flex items-center gap-2"><Brain className="h-4 w-4" /> What to memorize</CardTitle></CardHeader>
            <CardContent className="text-sm text-slate-700 leading-6">
              Memorize units, core formulas, meter placement rules, and the series/parallel behaviors. Those should become instant recall.
            </CardContent>
          </Card>
          <Card className="rounded-2xl shadow-sm border-slate-200">
            <CardHeader><CardTitle className="text-lg flex items-center gap-2"><ShieldCheck className="h-4 w-4" /> What to respect</CardTitle></CardHeader>
            <CardContent className="text-sm text-slate-700 leading-6">
              Safety is part of competence. Wrong assumptions around live circuits, meter mode, or stored energy can become real hazards fast.
            </CardContent>
          </Card>
        </div>
      </div>
    </div>
  );
}
