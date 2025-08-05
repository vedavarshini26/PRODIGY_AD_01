# PRODIGY_AD_01
SIMPLE ARITHMETIC CALCULATOR
main.dart

import 'package:flutter/material.dart';

void main() {
  runApp(MainApp());
}

class MainApp extends StatefulWidget {
  const MainApp({super.key});

  @override
  State<MainApp> createState() => _MainAppState();
}

class _MainAppState extends State<MainApp> {
  double size = 0;

  String inputValue = "";
  String calculatedValue = "";
  String operator = "";

  @override
  Widget build(BuildContext context) {

    size= MediaQuery.of(context).size.width/5;
    return MaterialApp(
      home: Scaffold(
        backgroundColor: Colors.black,
        body: Column(
          children : [ 
            Container(
              alignment:  Alignment.bottomRight,
              child: Text( inputValue , style: TextStyle(color: Colors.white, fontSize:90)),
            ),

            Column(
            children:[
            Row(
              children: [
              _calcButton("7",Colors.white54), 
              _calcButton("8",Colors.white54),
              _calcButton("9",Colors.white54),
              _calcButton("/",Colors.orange) 
              ]),
            Row(
              children: [
              _calcButton("4",Colors.white54), 
              _calcButton("5",Colors.white54),
              _calcButton("6",Colors.white54),
              _calcButton("*",Colors.orange) 
              ]),
            Row(
              children: [
              _calcButton("1",Colors.white54), 
              _calcButton("2",Colors.white54),
              _calcButton("3",Colors.white54),
              _calcButton("-",Colors.orange) 
              ]),
            Row(
              children: [
              _calcButton("0",Colors.white54), 
              _calcButton(".",Colors.white54),
              _calcButton("=",Colors.orange),
              _calcButton("+",Colors.orange) 
              ]
              ),
              ],
              ),
              _calcButton("Clear", Colors.black54),
          ],
        ),
      ),
    );
  }

Widget _calcButton(String text,Color bgcolor){
  return InkWell(
    onTap: (){
    if (text == "Clear") {
      setState(() {
        inputValue = "";
      });
    }
    else if (text == "+"|| text == "-" || text == "*" || text == "/"){
      setState(() {
        calculatedValue = inputValue;
        inputValue = "";

        operator = text;

      });
    }
    else if(text == "="){
     setState(() {
        //inputValue = calculatedValue + inputValue;

        if (operator == "+") {
          inputValue = (double.parse(calculatedValue) + double.parse(inputValue)).toString();
        } else if (operator == "-") {
          inputValue = (double.parse(calculatedValue) - double.parse(inputValue)).toString();
        } else if (operator == "*") {
          inputValue = (double.parse(calculatedValue) * double.parse(inputValue)).toString();
        } else if (operator == "/") {
          inputValue = (double.parse(calculatedValue) / double.parse(inputValue)).toString();
        }
     });
    }
    else {
      setState((){
        inputValue =inputValue + text;
    });
    }
},
  child :  Container(
                decoration: BoxDecoration(
                  color: bgcolor,
                  borderRadius: BorderRadius.circular(100),
                ),
                margin: EdgeInsets.all(10),
                height:size,
                width: size,
                alignment: Alignment.center,
                child: Text(text, style: TextStyle(color: Colors.white, fontSize: 30)),
               ));
}
}
